# aegir on HTCondor

This page describes how to run an aegir production on the CERN batch
system (HTCondor, through lxplus). It assumes you have an aegir clone in
your AFS work area that you built with `pixi cvmfs build`, as described
in [Installation: On lxplus](../simulation/installation.md#on-lxplus).
The jobs use that clone; nothing is installed on the worker nodes.

For the batch service itself (submit files, job flavours, quotas,
accounting groups), see the
[CERN batch documentation](https://batchdocs.web.cern.ch/). The
[HTCondor overview](index.md) covers the FairShip production scripts.

## Where things go

| What | Where | Why |
|:--|:--|:--|
| aegir clone and build | AFS work area, `/afs/cern.ch/work/<u>/<user>/aegir` | jobs read it; the home quota is too small |
| submit file, job script, logs | AFS, for example `/afs/cern.ch/work/<u>/<user>/aegir-prod/` | the schedds refuse `/eos` paths in submit files |
| geometry database, inputs, outputs | EOS, for example `/eos/user/<u>/<user>/aegir-prod/` | AFS is too small and too slow for data |
| environment (ROOT, Geant4, Phlex, ...) | CVMFS package cache | mounted by `pixi cvmfs` in every job |

## How a job gets its environment

`pixi cvmfs` works in a job as it does on lxplus. When it finds
`_CONDOR_SCRATCH_DIR`, it copies the clone's `pixi.toml` and `pixi.lock`
into the job's scratch directory, links the rest of the clone (including
`build/` and `workflows/`), and mounts the environment there with FUSE.
`$AEGIR_ROOT` then points to that copy. Every job mounts its own
environment, so jobs on the same node do not share state. The job log
starts with the same coverage line as on lxplus; if it lists packages to
download, every job downloads them, so fix that before you submit many
jobs.

Do not rebuild the clone while jobs that use it are queued or running.
For a production, keep a clone that you do not change, separate from the
one you develop in.

## Geometry database

The GeoModel workflows read `ship_geometry.db` from the current
directory. Build it once with the same environment and put it on EOS, so
that every job of a production uses the same file:

```bash
AEGIR=/afs/cern.ch/work/${USER:0:1}/$USER/aegir
PROD=/eos/user/${USER:0:1}/$USER/aegir-prod
mkdir -p $PROD/output /tmp/$USER/geometry
cd /tmp/$USER/geometry && rm -f ship_geometry.db &&
    pixi cvmfs $AEGIR build_geometry &&
    cp ship_geometry.db $PROD/ship_geometry.db.part &&
    mv $PROD/ship_geometry.db.part $PROD/ship_geometry.db
```

The `&&` chain copies the database only if the build succeeded, and
replaces the one on EOS only once the copy is complete, so neither a
failed build nor a failed copy leaves jobs reading a wrong or partial
`ship_geometry.db`.

`build_geometry` takes about 20 s and writes about 110 MB for the full
detector; `build_geometry --help` lists how to build a selection of
subsystems. To use a geometry from another branch of the
[geometry](https://github.com/ShipSoft/geometry) package, build the
database with that branch and copy it to EOS in the same way.

## Field maps

The workflows that use field maps (`lib.field_placements()`, as in
`gun_st_field.jsonnet`) read the muon shield and spectrometer maps from
the `ship-field-maps` package, which is part of the environment. Nothing
has to be copied for them.

## Job script

The script below runs one job of `fixed_target_production.jsonnet` (the
target and hadron absorber, with a scoring plane behind the absorber). It
takes the job number, the number of proton interactions and the first
seed of the production as arguments. Set `AEGIR` and `EOSDIR` to your
clone and production directory.

```bash
#!/bin/bash
# One aegir fixed-target production job on HTCondor.
# Usage: aegir_job.sh <job number> <events> <first seed>
set -euo pipefail

JOB=$1
export EVENTS=$2
export SEED=$(($3 + JOB))
# Name the output by seed: it is unique across submissions (see Seeds)
# and the same when a job is resubmitted.
TAG=$(printf 'seed%07d' "$SEED")

AEGIR=/afs/cern.ch/work/u/user/aegir
EOSHOST=eosuser.cern.ch
EOSDIR=/eos/user/u/user/aegir-prod
PIXI=/cvmfs/ship-nightlies.cern.ch/pixi/0.72.0-rattlerfs-layers-d5a7568/bin

echo "$TAG on $(hostname): $EVENTS events, seed $SEED"

# Skip jobs whose output is already on EOS, in case one is submitted twice
# (see Watching and collecting jobs).
if xrdfs "$EOSHOST" stat "$EOSDIR/output/$TAG.root" >/dev/null 2>&1; then
    echo "$TAG.root exists, nothing to do"
    exit 0
fi

xrdcp --nopbar "root://$EOSHOST/$EOSDIR/ship_geometry.db" ship_geometry.db

export PATH=$PIXI:$PATH
pixi cvmfs "$AEGIR" bash -c '
    jsonnet -J "$AEGIR_ROOT/workflows" \
        --tla-code seed="$SEED" --tla-code events="$EVENTS" \
        "$AEGIR_ROOT/workflows/fixed_target_production.jsonnet" > job.json
    phlex -j 1 -c job.json
'

# Copy under a temporary name and rename, so that a partial file never
# looks like finished output.
xrdcp --nopbar -f fixed_target_production.root "root://$EOSHOST/$EOSDIR/output/$TAG.root.part"
xrdfs "$EOSHOST" mv "$EOSDIR/output/$TAG.root.part" "$EOSDIR/output/$TAG.root"
```

Some details:

- `phlex` takes no workflow arguments itself, so `jsonnet` renders the
  workflow with them first. `-J "$AEGIR_ROOT/workflows"` lets a workflow
  of your own, outside the clone, import `lib.libsonnet`.
- The inner command is in single quotes, so that `bash` expands
  `$AEGIR_ROOT` inside the pixi environment, where it is set. This is why
  the script exports `SEED` and `EVENTS` instead of writing them into
  the command.
- `phlex -j 1` keeps Phlex to the one core the job asks for. By default
  it starts as many threads as the node has cores.
- The output names are fixed in the workflows (here
  `fixed_target_production.root`), so the script renames the file on
  EOS. `fixed_target_production.jsonnet` does not write events without a
  particle on the scoring plane, so a file has fewer entries than
  `events`, and a very short job can have none. The validation histograms
  (`fixed_target_production_validation.root`) can be copied in the same
  way if you need them.
- For a workspace on `/eos/experiment/ship/`, use `eospublic.cern.ch` as
  `EOSHOST`.

## Submit file

```text
executable            = aegir_job.sh
arguments             = $(ProcId) 1000 1000

output                = logs/$(ClusterId).$(ProcId).out
error                 = logs/$(ClusterId).$(ProcId).err
log                   = logs/$(ClusterId).log
transfer_output_files = ""

+JobFlavour           = "longlunch"
request_cpus          = 1
MY.WantOS             = "el9"

queue 100
```

`transfer_output_files = ""` stops HTCondor from copying the job's
scratch directory back into your AFS area; the script copies the output
to EOS itself. Create `logs/` before you submit, and check the file with
`condor_submit -dry-run - aegir.sub` first.

The schedds give 3 GB of memory per requested core and raise
`request_cpus` if you ask for more memory than that. A
`fixed_target_production` job with the full geometry peaked at 2.2 GB
and a `plane_replay` job at 2.3 GB, so the default of one core and 3 GB
is enough. Asking for `request_memory = 4 GB` gets you, and charges you
for, two cores.

## Seeds

Every job needs its own seed, and so does every submission. The script
uses the first seed of the production plus the job number, and names
the output after the seed, so that jobs of different submissions never
share a file name. Give each submission its own range: with `arguments = $(ProcId) 1000 1000` and
`queue 100` the jobs use seeds 1000 to 1099, so start the next
submission at 1100 or above. Without a `seed`, aegir draws a random one
in each job and logs it at startup, which also gives independent jobs
but makes a single job harder to reproduce.

## Second stage: jobs that read input files

`plane_replay.jsonnet` and `file_source` workflows read the output of an
earlier run. `file_source` opens `root://` URLs directly, so the input
does not need to be copied into the job. The number of entries is a
workflow argument; `scripts/count_entries.py` prints it.

To process one input file per job, list the URLs in a file, one per
line, and let HTCondor pass one to each job:

```text
arguments = $(ProcId) $(infile) 1000
queue infile from inputs.txt
```

The second argument is then the input URL instead of the number of
events, so the replay job script reads it as such:

```bash
#!/bin/bash
# One aegir plane_replay job on HTCondor.
# Usage: aegir_replay.sh <job number> <input URL> <first seed>
set -euo pipefail

JOB=$1
export IN=$2
export SEED=$(($3 + JOB))
TAG=$(printf 'seed%07d' "$SEED")

AEGIR=/afs/cern.ch/work/u/user/aegir
EOSHOST=eosuser.cern.ch
EOSDIR=/eos/user/u/user/aegir-prod
PIXI=/cvmfs/ship-nightlies.cern.ch/pixi/0.72.0-rattlerfs-layers-d5a7568/bin

if xrdfs "$EOSHOST" stat "$EOSDIR/replay/$TAG.root" >/dev/null 2>&1; then
    echo "$TAG.root exists, nothing to do"
    exit 0
fi

xrdcp --nopbar "root://$EOSHOST/$EOSDIR/ship_geometry.db" ship_geometry.db

export PATH=$PIXI:$PATH
pixi cvmfs "$AEGIR" bash -c '
    N=$(python3 "$AEGIR_ROOT/scripts/count_entries.py" "$IN")
    jsonnet -J "$AEGIR_ROOT/workflows" --tla-str infile="$IN" \
        --tla-code events="$N" --tla-code seed="$SEED" \
        "$AEGIR_ROOT/workflows/plane_replay.jsonnet" > job.json
    phlex -j 1 -c job.json
'

xrdcp --nopbar -f plane_replay.root "root://$EOSHOST/$EOSDIR/replay/$TAG.root.part"
xrdfs "$EOSHOST" mv "$EOSDIR/replay/$TAG.root.part" "$EOSDIR/replay/$TAG.root"
```

Create `$PROD/replay` before you submit.

For long input files, split them with the `skip` argument of
`plane_replay.jsonnet` and a smaller `events`.

## Sizing jobs

Measure with one short test job before you submit a production:

```bash
condor_submit aegir.sub          # with queue 1 and a small event count
grep -E "MemoryUsage|Run Remote Usage" logs/<cluster>.log
```

aegir also prints the CPU time, the wall time and the peak memory at the
end of the job's `.out` file. Each job spends one to three minutes on
start-up (mounting the environment, loading the geometry, reading the
Geant4 data from CVMFS) before the first event. A test job of 20 proton
interactions took four minutes in all, three of them for start-up. Make
jobs long enough that this does not matter, for example one to a few
hours. Then pick the `+JobFlavour` with about twice the measured run
time:

| Flavour | Maximum run time |
|:--|:--|
| `espresso` | 20 minutes |
| `microcentury` | 1 hour |
| `longlunch` | 2 hours |
| `workday` | 8 hours |
| `tomorrow` | 1 day |
| `testmatch` | 3 days |
| `nextweek` | 1 week |

Jobs that run longer than their flavour are killed. Shorter flavours
start sooner.

As an example of the scale, replaying muons from behind the hadron
absorber through the full detector took about 0.27 CPU s per muon. A
job of 10 000 muons then takes about 45 minutes, and the 1.6 × 10<sup>7</sup>
muons of one muon background sample need about 1200 CPU hours.

## Watching and collecting jobs

```bash
condor_q                                   # summary
condor_q -hold -af ClusterId ProcId HoldReason
grep -A1 "Job terminated" logs/<cluster>.log
```

After a failure, submit only the jobs whose output is missing. Submitting
the whole production again would also work, since jobs whose output is
already on EOS exit straight away, but each of them still takes a slot
and counts against your group's HTCondor share. For the 100 jobs of the
submit file above, list the missing job numbers:

```bash
PROD=/eos/user/${USER:0:1}/$USER/aegir-prod
ls $PROD/output > done.txt
for JOB in $(seq 0 99); do
    grep -qx "$(printf 'seed%07d' $((1000 + JOB))).root" done.txt || echo $JOB
done > missing.txt
```

and submit them with the same first seed, so that every job gets back
its own seed and output name:

```text
arguments = $(JOB) 1000 1000
queue JOB from missing.txt
```

For replay jobs, the job number is the line of the URL in `inputs.txt`,
counted from 0, so keep it next to the URL:

```bash
ls $PROD/replay > done.txt
awk '{print NR - 1, $0}' inputs.txt | while read -r JOB URL; do
    grep -qx "$(printf 'seed%07d' $((1000 + JOB))).root" done.txt || echo "$JOB $URL"
done > missing.txt
```

```text
arguments = $(JOB) $(infile) 1000
queue JOB, infile from missing.txt
```

## What is shared with FairShip

The `pixi cvmfs` mechanism, the pixi build on CVMFS and the package
cache are the same as for FairShip; see
[FairShip on lxplus](../fairship/installation.md#on-lxplus-afs). The
difference is that FairShip also has ready-made environments under
`/cvmfs/ship.cern.ch/pixi-envs/fairship/`, which a job can use with
`source .../activate` and no clone at all. aegir has none yet.

## Current limitations

- There is no published aegir environment on CVMFS. Every production
  needs a clone built with `pixi cvmfs build` in someone's AFS or EOS
  area.
- The released `aegir` conda package is not in the CVMFS package cache.
  A workspace that installs it instead of building aegir had to download
  52 of its 248 packages (613 MB compressed) in December 2026, in every
  job.
- The pixi on CVMFS (0.72) cannot read the current aegir `pixi.lock`
  without the change described in
  [Installation: On lxplus](../simulation/installation.md#on-lxplus).
