## Supported Components and Regression Tests

### **List of Model Components:**

| Component | Build  | Tested   | Issues  | Hash of Upstream |
|-----------|--------|----------|---------|------------------|
| [ADCIRC](https://github.com/oceanmodeling/adcirc) | Done | Done | None | |
| [FVCOM](https://github.com/oceanmodeling/fvcom) | Done | Done | Reproducibility issue | |
| [SCHISM](https://github.com/oceanmodeling/schism) | Done | Done | None | synced with [d40008f](https://github.com/schism-dev/schism/commit/d40008fa52bad5fd361644a9f738dbe69d04cada)|
| [SCHISM-ESMF](https://github.com/oceanmodeling/schism-esmf) | Done | Done | None | synced with [2c9d178](https://github.com/oceanmodeling/schism-esmf/commit/2c9d1784d7c6f1c7e0b9d5c3f83ebca1a14cbd90)|
| [ROMS](https://github.com/oceanmodeling/roms) | Done | Done | None | |
| [WW3](https://github.com/oceanmodeling/ww3) | Done | Done | None | |
| [PAHM](https://github.com/noaa-ocs-modeling/PaHM) | Done | Partly | None | synced with [3bca960](https://github.com/noaa-ocs-modeling/PaHM/commit/3bca960fb596531bf9f2d7c8c17b22aa4c19d35c) |

### **List of Regression Tests:**

**C:** Connector

**D:** Driver (for standalone tests)

**I:** Internally coupled. The coupling is not managed by ESMF/NUOPC.

**M:** Mediator

**?:** Not known




| RT | Active Components | C / D / I / M  | Compilers | Has Debug Test | Issues | Has Baseline |
|----|-------------------|----------------|-----------|----------------|--------|--------------|
| coastal_ike_shinnecock_atm2adc | DATM+ADCIRC | M | Intel | No | No | Yes, PASS |
| coastal_scituateharbor_atm2fvc | DATM+FVCOM | M | Intel | No | Yes | Yes, FAIL https://github.com/oceanmodeling/FVCOM/issues/2 |
| coastal_ike_shinnecock_atm2sch | DATM+SCHISM | M | Intel | No | No | Yes, PASS |
| coastal_ike_shinnecock_atm2sch2ww3 | DATM+SCHISM+WW3 | M | Intel, GNU | No | No | Yes, PASS |
| coastal_irene_atm2roms | DATM+ROMS | M | Intel, GNU | No | No | Yes, PASS |
| coastal_ike_shinnecock_ww3 | WW3 | D | Intel | No | No | Yes, PASS |
| coastal_ike_shinnecock_atm2ww3 | DATM+WW3 | M | Intel | No | No | Yes, PASS |


## Testing Platforms

The baselines are only generated for the tests that are marked as bold in the above list.

- **Frontera:** needs to be updated
```
RT Directory: /work2/01118/tg803972/frontera/RT
Baseline Directory: /work2/01118/tg803972/frontera/RT/NEMSfv3gfs/develop-20240126
```

- **Hercules:** updated on 10/28/2024
```
RT directory: /work2/noaa/nems/tufuk/RT
Baseline Directory: /work2/noaa/nems/tufuk/RT/NEMSfv3gfs/develop-20241011
```

- **Orion:** needs to be updated
```
RT directory: /work/noaa/nems/tufuk/RT
Baseline Directory: /work/noaa/nems/tufuk/RT/NEMSfv3gfs/develop-20240126
```