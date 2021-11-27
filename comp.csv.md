# comp.csv
Input file for computational conditions.
Four lines are required in the csv format.
Five items in each line. 
“#” denotes comment lines.
## Line 1: Basic computational conditions
### calcType:
Choose calculation type out of the following two types.
* **time_evolution**: Simulation for time evolution of a given system with initial conditions
* **impedance**: Simulation for impedance spectroscopy. The profiles of defect concentrations and electric field in the steady state should be prepared by time_evolution simulations as a pre-process. The two files of conc_fin.csv and efield_fin.csv in the steady state are used as conc.csv and efield.csv in the the impedance simulation. A small perturbation current is additionally required in the impedance simulation.

### Temperature [K]:
Temperature of the system

### I [A/cm<sup>2</sup>]:
Current density

### n_print [integer]:
_n_print_ lines are output in the profile files.
If _n_print_ = 0, information at all time steps are output. _n_print_ time steps are sampled at equal intervals for output at _n_print_ > 0, while _n_print_ time steps are sampled according to the change in total voltage between both ends at _n_print_ < 0.

### n_figs [integer]:
Profiles of defect concentrations and electric field are output _n_figs_ times during the simulation.
