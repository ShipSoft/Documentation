# Geometry

The SHiP detector geometry, implemented in C++23 with
[GeoModel](https://geomodel.web.cern.ch/). The simulation, digitisation and
reconstruction packages all read it, either directly or through the
[Geometry Service](../geometry_service/index.md).

Repository: [ShipSoft/Geometry](https://github.com/ShipSoft/Geometry)

API reference: [Doxygen](https://shipsoft.github.io/Geometry/)

## Building the geometry database

```bash
git clone https://github.com/ShipSoft/Geometry.git
cd Geometry
pixi run test       # configure, build and run the unit tests
pixi run geometry   # write build/ship_geometry.db
pixi run gdml       # convert it to build/ship_geometry.gdml
```

Open the `.db` file in `gmex` to browse the geometry. `pixi run geometry` builds
the default configuration; another one is built with, for example,

```bash
./build/apps/build_geometry --config hcal-lhcb-v1 -o build/ship_geometry_hcal-lhcb-v1.db
```

`--list-configs` lists them, and the database records which one it holds.

## Conventions

- Origin at the target front face (first tungsten disk).
- z along the beam (positive downstream), y vertical (up), x completing a
  right-handed system.
- Lengths in mm, angles in radians. The beam axis is 1.7 m above the TCC8
  floor at the origin and 3.364 m above the ECN3 floor.

Each subsystem is a factory class under `subsystems/<Name>/` that registers
itself. A configuration names the subsystems that make up one complete
detector: `hcal-ship-v1`, the default, has the SHiP iron/PVT HCAL
(`Calorimeter`), and `hcal-lhcb-v1` has an LHCb-type HCAL (`CalorimeterLhcb`)
instead. `SHiP::geometry::DetectorBuilder` places the subsystems of the default
configuration in the world. The repository README has the
[status table](https://github.com/ShipSoft/Geometry#implementation-status)
for each subsystem and the steps to add or modify one.

## Using it

The conda package is `shipgeometry` on
[prefix.dev/ship-experiment/stable](https://prefix.dev/channels/@ship-experiment/stable). In CMake:

```cmake
find_package(SHiPGeometry CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE SHiP::Geometry)
```
