**List of Model Components:**

| Component | Build  | Tested   | Issues  |
|-----------|--------|----------|---------|
| ADCIRC    | Done   | Partly   | Trying to finalize the RTs and check export states. NUOPC "cap" needs to be cleaned. |
| FVCOM     | Done   | Partly   | Trying to finalize the RTs and check export states. NUOPC "cap" needs to be cleaned. |
| SCHISM    | Done   | Done     | Trying to finalize the RTs. |
| ROMS      | Done   | Done     | None. It is fully functional. |
| WW3       | Done   | Partly   | Trying to finalize the RTs and resolve the issue with standalone test |

**List of Regression Tests:**

**C:** Connector

**D:** Driver (for standalone tests)

**I:** Internally coupled. The coupling is not managed by ESMF/NUOPC.

**M:** Mediator

**?:** Not known

| RT | Active Components | C / D / I / M  | Status | Issues | Has Baseline |
|----|-------------------|------------------------------|--------|--------|--------------|
| coastal_florence_hsofs_atm2adc | DATM+ADCIRC | M | Testing | Trying to use unstructured data through CDEPS | |
| **coastal_ike_shinnecock_atm2adc** | DATM+ADCIRC | M | Done | No | |
| coastal_florence_hsofs.atm2adc2ww3 | DATM+ADCIRC+WW3 | M | N/A | | |
| coastal_ike_shinnecock.atm2adc2ww3 | DATM+ADCIRC+WW3 | M | N/A | | |
| coastal_florence_hsofs.pam2adc | PAHM+ADCIRC | ?| N/A | | |
| coastal_sandy_shinnecock.pam2adc | PAHM+ADCIRC | ? | N/A | | |
| coastal_florence_hsofs.pam2adc2ww3 | PAHM+ADCIRC+WW3 | ? | N/A | | |
| coastal_sandy_shinnecock.pam2adc2ww3 | PAHM+ADCIRC+WW3 | ? | N/A | | |
| coastal_scituateharbor_atm2fvc | DATM+FVCOM | M | Testing | Need to have WW3 configuration to test export states | |
| coastal_florence_hsofs.atm2sch | DATM+SCHISM | ? | N/A | | |
| **coastal_ike_shinnecock_atm2sch** | DATM+SCHISM | M | Done | No | |
| coastal_florence_hsofs.atm2sch2ww3 | DATM+SCHISM+WW3 | ? | N/A | | |
| **coastal_ike_shinnecock_atm2sch2ww3** | DATM+SCHISM+WW3 | M | Done | No | |
| coastal_florence_hsofs_sch_pam   | PAHM+SCHISM | I | Testing | Missing input files and also configuration needs fix | |
| coastal_sandy_shinnecock_sch_pam | PAHM+SCHISM | I | Testing | Configuration needs fix | |
| coastal_florence_hsofs_pam2sch   | PAHM+SCHISM | M | Testing | Missing input files and also configuration needs fix | |
| coastal_sandy_shinnecock_pam2sch | PAHM+SCHISM | M | Testing | Configuration needs fix | |
| coastal_florence_hsofs.pam2sch2ww3 | PAHM+SCHISM+WW3 | M | Testing | Missing input files and also configuration needs fix | |
| coastal_sandy_shinnecock_pam2sch2ww3 | PAHM+SCHISM+WW3 | ? | N/A | | |
| **coastal_irene_atm2roms** | DATM+ROMS | M | Done | [Issue #1](https://github.com/oceanmodeling/roms/issues/1) | |
| coastal_ike_shinnecock_ww3     | WW3 | D | Testing | [Issue #2](https://github.com/oceanmodeling/WW3/issues/2) | |
| **coastal_ike_shinnecock_atm2ww3** | DATM+WW3 | M | Done | [Issue #3](https://github.com/oceanmodeling/WW3/issues/3) | |


**Baseline Directory:**
- **Orion:**