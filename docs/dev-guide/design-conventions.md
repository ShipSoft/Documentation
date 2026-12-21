# Design conventions

Amaru, the new SHiP software framework, runs on
[phlex](https://github.com/Framework-R-D/phlex), which schedules algorithms as nodes of a data-flow graph and may run any of
them on any thread, in any order the graph allows. An algorithm whose
result depends only on its inputs can be scheduled freely, tested
without the framework and rerun for a single event. This page lists
the rules that keep the code in aegir, aegir-genie, Shannon, Trout and
the libraries they share in that form.

The rules apply to new and changed code. Much of the existing code
predates them, so check a pattern against this page before copying it.

## Kernels and plugins

A phlex plugin source file reads its configuration and registers
nodes. The algorithm itself is a free function in the repository's
core library (`<package>_core`, headers under
`include/SHiP/<package>/`), which doesn't link phlex:

```cpp
// include/SHiP/shannon/digitise.hpp
[[nodiscard]] std::tuple<DigitisedHits, DigitisationDiagnostics>
digitise_event(DigitisationConfig const& config,
               std::span<SimHit const> hits,
               std::uint32_t seed, std::uint64_t event_key);
```

```cpp
// src/digitise_hits.cpp
PHLEX_REGISTER_ALGORITHMS(m, config)
{
  auto const cfg = read_digitisation_config(config);
  m.transform("digitise_hits",
              [cfg](phlex::handle<std::vector<SHiP::SimHit>> hits) {
                return SHiP::shannon::digitise_event(
                  cfg.digitisation, *hits, cfg.seed, hits.data_cell_index().hash());
              },
              phlex::concurrency::unlimited)
    /* input_family, output_product_suffixes */;
}
```

Code in an anonymous namespace of a plugin can't be reached by a test,
so nothing beyond registration belongs there.

Every kernel has a Catch2 unit test that calls it directly.

## State

A function's inputs are its parameters. In library and kernel code,
don't use:

- `thread_local` variables, or `static` and namespace-scope variables
  that aren't `const`;
- `std::call_once` and `std::once_flag` for lazy initialisation;
- `mutable` members;
- `std::getenv`, the clock, or the file system to find something the
  caller could have passed in;
- `const_cast`.

Paths come from the job configuration. The plugin resolves them once
at registration and passes the result on.

Data products are value aggregates with a defaulted `operator==`. A
product holds data. An object that does work, such as a track fitter
or a geometry service, is a resource.

### Resources

Anything built once per job and shared by algorithms (geometry, field,
the Geant4 master, a tracking engine) is a phlex resource. Resource
plugins are loaded before modules, so a resource that can't be built
stops the job at start-up, before the first event:

```cpp
PHLEX_REGISTER_RESOURCES(r, config)
{
  r.add_unlimited_resource<DetectorField>(load_field(config));
}
```

An algorithm asks for a resource by appending it to its inputs and
receives a `T const*`:

```cpp
m.transform("fit_seed", fit_seed, phlex::concurrency::unlimited)
  .input_family(/* product selectors */, phlex::resource<DetectorField>{});
```

phlex 0.4 has three limits that shape how we use them:

- A job has one resource per C++ type.
- A resource can't depend on another resource, and a module can't read
  one while it registers. Resources that need each other are therefore
  built and registered together by one plugin.
- Providers can't request resources.

A resource that isn't thread-safe is registered with
`add_serialized_resource`. Algorithms then receive its token one at a
time.

### Random numbers

Random numbers come from
[ship-random](https://github.com/ShipSoft/ship-random) only. A stream
is identified by the job seed, a stream constant for the purpose, and
the data cell index of the event. Build it inside the function that
draws from it. Each repository keeps its stream constants in one
header, so that two purposes can't share a stream by accident.

A job without a configured seed draws one and logs it. Nothing else
may be non-deterministic: the same seed gives the same output for any
number of threads, and every algorithm that draws random numbers has a
test with pinned values.

### Process boundaries

Some global state belongs to the libraries underneath us and can't be
passed as a parameter. Each case is confined to one place and marked
with an `// amaru-boundary:` comment that says why.

| Boundary | Why it is global | Where it is touched |
| --- | --- | --- |
| `SHiP::geometry_thread()` | Geant4 sizes its per-thread geometry data from the thread that built the geometry, process-wide (Geant4 bug 2747), so every Geant4 geometry in the process is built on one thread | Resource plugins call the accessor. Library functions take a `GeometryThread&` |
| Geant4 run manager, worker kernels and stores | Geant4 keeps them in singletons and thread-local storage | aegir's Geant4 resource and module |
| GENIE's `RandomGen`, ROOT's `gRandom`, Pythia 6 common blocks | The generators read them directly | aegir-genie's driver, behind a serialized resource |

## Errors

A function that can fail says so in its return type:

- A library function returns `std::expected<T, Error>` and is
  `[[nodiscard]]`.
- A per-event kernel returns its result together with a diagnostics
  value that counts what it rejected and why. phlex splits a returned
  tuple into separate products, so the counts travel next to the data.
  A fold sums them over the job and the total is reported once at the
  end.

Nothing is dropped without being counted. A hit that can't be
digitised, a seed that doesn't fit and a failed track fit each
increment a named counter.

Exceptions are for two places. A plugin throws at registration when
its configuration is wrong. A job-layer node throws at the end of the
job when the diagnostics say the output can't be trusted, or when a
file couldn't be closed. A `catch (...)` that doesn't rethrow hides the
failure and isn't allowed.

Don't return `std::expected` as a data product for now. phlex 0.4
can't tell such types apart when it matches products, and filtering on
them uses an API that is still marked experimental.

## Configuration

Numbers that tune an algorithm live in a `*Config` aggregate with
typed units, filled from the job configuration with the current values
as defaults. The kernel takes the aggregate as a parameter. A unit
test can then run the kernel with different values, and the job
records what it ran with.

Every module takes the `layer` and the creator names of its inputs
from the configuration.

## Output

Destructors don't write files. phlex has no end-of-job hook, so output
is a fold whose result a job-layer node consumes:

- Histograms are filled into a value by a fold over the events.
- An event writer appends in a fold whose result marks the last write,
  for example the number of entries written.
- One job-layer observer consumes these results. It closes the event
  file, writes the histograms and throws if either fails.

The files are finished in one node because job-layer nodes run
concurrently like any others, and ROOT's file and class bookkeeping
isn't thread-safe. Two nodes that each close a ROOT file at the end of
the job can crash.

A job that stops during the event loop leaves no histogram file. A
partial one would look complete.

### Drivers list the job as a layer

A fold over the whole job only hands on its result if the driver's
hierarchy lists the job as a layer of its own:

```cpp
return d.driver(
    phlex::fixed_hierarchy{std::vector<std::vector<std::string>>{{"job"}, {"job", layer}}},
    /* driver function */);
```

With `{"job", layer}` alone, phlex 0.4 never tells the fold that the
job is over. The job-layer observers then don't run, the output isn't
finished, and the only sign is a "Cached accumulators" warning at the
end of the log. The `generate_layers` driver lists the job itself, so a
test that uses it doesn't show the problem. Test the end-of-job nodes
with the driver the production workflow uses.
