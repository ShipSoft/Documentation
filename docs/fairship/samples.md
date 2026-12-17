# Samples

Current samples are located on CERN EOS:

```text
/eos/experiment/ship/simulation/bkg/
```

## Target production

The samples with the final 2026 target are located in `root://eospublic.cern.ch//eos/experiment/ship/simulation/bkg/Mbias2026/{SITE}/merged_final_target`.
If you want to run a small study, it might be worth using only one folder. Use one of the following
   - `ecut1GeV_dimuonboost100_wfield_2609`: for neutrino studies, where a smaller energy cut is applied
   - `ecut5GeV_dimuonboost100_wfield_2609`: for any other study, where the default cut is applied (muons with lower energies will not make it past the hadron absorber)
   - `ecut20GeV_dimuonboost100_wfield_2611`: for studies requiring higher stats (note the higher energy cut)



| SITE | File location | Energy cut | Field | Dimuon boost | Number of PoTs ($ \times 10^{9}$) | pixi version |
|--------------|---------------|------------|-------|--------------|----------------|-------------|
| CERN | `ecut1GeV_dimuonboost1_2609`  | 1 GeV | No | No | 0.976 | 26.09 |
| CERN | `ecut1GeV_dimuonboost100_2609`  | 1 GeV | No | Yes (100) | 1.4646 | 26.09 |
| CERN | `ecut1GeV_dimuonboost100_wfield_2609`  | 1 GeV | Yes | Yes (100) | 0.9272 | 26.09 |
| CERN | `ecut5GeV_dimuonboost100_2609`  | 5 GeV | No | Yes (100) | 4.14528 | 26.09 |
| CERN | `ecut5GeV_dimuonboost100_wfield_2609`  | 5 GeV | Yes | Yes (100) | 7.2256 | 26.09 |
| CERN | `ecut200GeV_dimuonboost100_wfield_2610`  | 200 GeV | Yes | Yes (100) | 89.288 | 26.10 | 
| CERN | `ecut300GeV_dimuonboost100_wfield_2610`  | 300 GeV | Yes | Yes (100) | 149.555 | 26.10 |
| GridPP | `ecut20GeV_dimuonboost100_2609`  | 20 GeV | No | Yes (100) | 12.338 | 26.09 |
| GridPP | `ecut20GeV_dimuonboost100_wfield_2609`  | 20 GeV | Yes | Yes (100) | 27.313 | 26.09 |
| GridPP | `ecut20GeV_dimuonboost100_wfield_2611`  | 20 GeV | Yes | Yes (100) | 33.72 | 26.10 (be careful!) |


The samples with the intermediate 2026 target are located in `root://eospublic.cern.ch//eos/experiment/ship/simulation/bkg/Mbias2026/{SITE}/merged` -- only use them if you have a good reason to do it.
    - Geometry: default geometry (`$FAIRSHIP/geometry/target_config.yaml`) corresponding to "intermediate target" version 

| SITE | File location | Energy cut | Field | Dimuon boost | Number of PoTs ($ \times 10^{9}$) | stack version |
|--------------|---------------|------------|-------|--------------|----------------|---------------|
| CERN | `ecut1GeV_dimuonboost100` | 1 GeV | No | Yes (100) | 1.8136 | 26.03 |
| CERN | `ecut5GeV_dimuonboost1` | 5 GeV | No | No | 2.7522 | 26.03 |
| CERN | `ecut5GeV_dimuonboost100`  | 5 GeV | No | Yes (100) | 2.7754 | 26.03 |
| CERN | `ecut5GeV_dimuonboost100_2604` | 5 GeV | No | Yes (100) | 8.3072 | 26.04 |
| CERN | `ecut5GeV_dimuonboost100_2604_2` | 5 GeV | No | Yes (100) | 2.79184 | 26.04 |
| GridPP | `ecut30GeV_dimuonboost1`  | 30 GeV | No | No | 19.544 | 26.03 |
| GridPP | `ecut70GeV_dimuonboost1`  | 70 GeV | No | No | 8.515 | 26.03 |
| GridPP | `ecut70GeV_dimuonboost100`  | 70 GeV | No | Yes (100) | 73.820 | 26.03 |


A small production was also run in 2025 as shown below
    - Description: Series of files generated at CERN in December 2025. Note that the parent of the particles cannot be accessed in these samples, due to a bug in FairShip 25.12
    - Geometry: default geometry ([`geometry/target_config_Jun25.yaml`](https://github.com/ShipSoft/FairShip/blob/25.12/geometry/target_config_Jun25.yaml), which only exists up to FairShip 25.12)

The samples are located in `root://eospublic.cern.ch//eos/experiment/ship/simulation/bkg/Mbias2025/CERN_combined_weighted/`
| SITE | File location | Energy cut | Field | Dimuon boost | Number of PoTs ($ \times 10^{9}$) | stack version |
|--------------|---------------|------------|-------|--------------|----------------|---------------|
| CERN | `33` | 1 GeV | No | No | 0.526 | 25.12 |
| CERN | `34` | 1 GeV | No | Yes (100) | 1.8 | 25.12 |

## Content of the different subfolders

The following subfolders are not documented here yet: `MuonBack_2024helium`,
`MuonDIS`, `MuonDIS_2024helium`, `NeutrinoDIS_2024helium`,
`NeutrinoDIS_2024helium_noCavern` and `NeutrinoDIS_2024helium_noCavern_v2`.

On current FairShip, `$FAIRSHIP/geometry/target_config.yaml` corresponds to the latest target.
