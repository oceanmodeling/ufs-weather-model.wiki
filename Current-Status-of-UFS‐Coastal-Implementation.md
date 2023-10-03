| Component | Build  | Tested   | Issues  | RTs |
|-----------|--------|----------|---------|-----|
| ADCIRC    | Done   | Partly   | `florence_hsofs_atm2adc` test case is not working with CMEPS mediator due to the issue in the definition of weir nodes/boundaries - looking to ADCIRC Prep code to fix it | |
| FVCOM     | Done   | No       | The ghost elements need to be removed from ESMF Mesh to make it compatible with CMEPS. The NUOPC "cap" also need to be finalized. | |
| SCHISM    | Done   | Done     | Still working on bringing three-components coupled configuration `ike_shinnecock.atm2sch2ww3` test configuration as RT  | |
| ROMS      | Done   | Done     | N/A        | coastal_irene_atm2roms |
| WW3       | Done   | Partly   | The same WW3 version shipped with ufs-weather-model is used with coastal configurations. `coastal_ike_shinnecock_atm2ww3`is currently working but output needs to be checked and requires configuration changes to write output. ||