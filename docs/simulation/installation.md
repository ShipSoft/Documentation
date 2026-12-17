# Installation

Aegir is built with [pixi](https://pixi.sh). Two use cases:

## Just running the framework

If you only need to run workflows (e.g. update `.jsonnet` files, drive
existing simulations), consume the pre-built `aegir` package from the
[prefix.dev/ship-experiment/stable](https://prefix.dev/channels/@ship-experiment/stable) channel:

```bash
pixi init my-aegir-workspace
cd my-aegir-workspace
pixi workspace channel add https://prefix.dev/ship-experiment/stable
pixi add aegir
pixi run phlex -c <path-to-workflow>.jsonnet
```

The package installs its example workflows under
`$CONDA_PREFIX/share/aegir/workflows/`. Copy one into your workspace as a
starting point, together with `lib.libsonnet`, which most of them import.

## Building from source

For changes to the C++ code, clone and build:

```bash
git clone https://github.com/ShipSoft/aegir.git
cd aegir
pixi run build
```

`pixi run build` depends on `configure`, so a fresh checkout becomes a
ready-to-run environment in one command. See the
[aegir README](https://github.com/ShipSoft/aegir#building-with-pixi-recommended)
for the full list of tasks (`test`, `smoke`, `clean`, …) and the
`pixi shell` vs `pixi run` workflow.

## On lxplus

There is no ready-made aegir environment on CVMFS. FairShip has one
under `/cvmfs/ship.cern.ch/pixi-envs/fairship/`; aegir does not. A plain
`pixi run build` would install the whole environment (several GB) into
`.pixi/` inside your clone, which does not fit in an AFS quota. Use the
pixi build published on CVMFS with its `pixi cvmfs` extension instead,
as for [FairShip on lxplus](../fairship/installation.md#on-lxplus-afs).
It mounts the locked environment from the shared package cache in
`/cvmfs/ship.cern.ch/pixi-cache/`, which is refreshed every night from
aegir's `main`, so nothing is downloaded. Only the build directory
(about 20 MB) is written to your clone.

Put the clone in your AFS work area rather than in your home directory,
so that it does not count against the home quota:

```bash
export PATH=/cvmfs/ship-nightlies.cern.ch/pixi/0.72.0-rattlerfs-layers-d5a7568/bin:$PATH
cd /afs/cern.ch/work/${USER:0:1}/$USER
git clone https://github.com/ShipSoft/aegir.git
cd aegir
pixi cvmfs build    # build (once, and again after code changes)
```

The first line of the output should say
`CVMFS provides all N packages of 'default'; nothing to download`. If it
lists packages to download, your branch has a newer `pixi.lock` than the
cache; the next nightly update fixes that once the lock is on `main`.
The build takes about three minutes.

> [!WARNING]
> The pixi on CVMFS (0.72) cannot read lock files written by newer pixi
> versions, which record the `__unix` virtual package as `__unix=0`
> instead of `__unix=0=0`. aegir's `pixi.lock` has had the new form since
> December 2026, and `pixi cvmfs` then fails with
> `lock file not up-to-date with the workspace`. Until a newer pixi is
> published on CVMFS, change the two lines back in your clone:
>
> ```bash
> sed -i 's/^  - __unix=0$/  - __unix=0=0/' pixi.lock
> ```
>
> Keep this change out of your commits, and run `pixi cvmfs build`
> again afterwards.

Run workflows in a directory of your own, because outputs go to the
current directory, and pass the clone as the first argument:

```bash
AEGIR=/afs/cern.ch/work/${USER:0:1}/$USER/aegir
mkdir -p /tmp/$USER/aegir-run && cd /tmp/$USER/aegir-run
pixi cvmfs $AEGIR phlex -c $AEGIR/workflows/gun_st.jsonnet
```

Variables of the environment, such as `$AEGIR_ROOT`, are not expanded in
a command given this way, even in single quotes. Write the path out, as
above, or wrap the command in `bash -c '...'`.

`pixi cvmfs <clone>` without a command opens a shell in the environment,
with `phlex`, `jsonnet`, `build_geometry` and the variables described in
[Running](running.md). The general notes for
[FairShip on lxplus](../fairship/installation.md#on-lxplus-afs) apply
here too. For batch jobs, see [aegir on HTCondor](../htcondor/aegir.md).
