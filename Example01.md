A steady state under the open circuit condition

### System:
Fuel cell: RES_L | LYTE | RES_R

### Layer:
Single layer electrolyte (LYTE)

### Left reservoir:
fuel electrode (RES_L)

### Right reservoir:
air electrode (RES_R)

### Defect species:
Proton (H), Oxygen vacancy (VO), hole (h) (& immobile dopants)

### Layer thickness:
100 &mu;m

### Number of space elements (n_elem):
101 or 201

### Initial electric field:
zero [V/cm] at all positions

### Input examples:
Three types of initial defect concentration profiles

* **Input1-_n_elem_**

  Initial defect concentrations are constant at _c_<sub>L</sub> (same as the fuel electrode side)

  Not converged by the criteria based on the change rates in defect concentrations and electric field.

  Converged successfully by using the criterion based on the change in cell voltage.

* **Input2-_n_elem_**

  Initial defect concentrations are constant at _c_<sub>R</sub> (same as the air electrode side)

  Using default setting, hole concentrations become zero at the first step, and the simulation is aborted.

  If the lower bound of hole concentration is set to 1.0E-20 in defect.csv, the same steady state as that of input1 can be obtained.

* **Input 3-_n_elem_**

  Initial defect concentrations are interpolated using _c_<sub>L</sub> and _c_<sub>R</sub>.

  The converged steady state is different from those by inputs1&2, meaning that the convergence depends on initial profiles!
