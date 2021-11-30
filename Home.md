# Welcome to PoNPs!
**PoNPs** is a Numerical simulator for the one-dimensional Poisson-Nernst-Planck (1D-PNP) systems. The 1D-PNP equations are numerically solved, to acquire the time dependences of charge-carrier concentration profiles and electric potential (or electric field) profile. A steady state (constant current), a transition process from a steady state to another, and an impedance spectrum can be analyzed. The diffusion coefficients of all charge carriers should be specified for each of multiple layers. In addition, the rate constants and standard Gibbs energy changes of inter-layer and intra-layer reactions should also be specified. Both ends of a given system contact reservoirs of charge carriers, where the concentration of each charge carrier is constant at a given value.
Since **PoNPs** was written for all-solid-state systems, charge carriers are hereafter called defects in crystals. This code is applicable to any systems including charge-neutral defects and/or liquid and gas phases in principle, although the convection cannot be treated.
**PoNPs** was written by Kazuaki Toyoura. Dr. Katsuhiro Ueno has great contribution to the code development with many bug reports and fruitful discussions based on electrochemistry and defect chemistry. The following paper is referred for writing this code, and several advanced features are newly added in **PoNPs**.

T. R. Brumleve and R. P. Buck, Numerical solution of the Nernst-Planck and Poisson equation system with applications to membrane electrochemistry and solid state physics, Journal of Electroanalytical Chemistry and Interfacial Electrochemistry 90, 1-31 (1978).


![PoNPs_image1](https://user-images.githubusercontent.com/93914342/143585220-3ca84206-21a6-49ce-a096-33890d899cf2.png)

# Demo
A steady state (constant current), a transition process from a steady state to another, and an impedance spectrum can be treated in **PoNPs**.

* Time evolution of defect concentrations and electric potential 
![profile](https://user-images.githubusercontent.com/93914342/142352821-9c66bdfb-6317-452a-8758-1bca05ddfb7e.gif)

* Nyquist plot
![impedance-1](https://user-images.githubusercontent.com/93914342/142379603-315a1925-762d-4cd2-b916-bfbf480d83fe.png)

* Bode diagram
![Bode-1](https://user-images.githubusercontent.com/93914342/142375814-73c40b34-6633-4530-bac9-6c0506c4485e.png)

# Documentation
## Programming language
Python 3.x (installed through [anaconda](https://www.anaconda.com/products/individual))

Imported modules in PoNPs: numpy, scipy, matplotlib, argparse, copy, datetime, os, sys

## Installation
Just download all files in [the PoNPs repository](https://github.com/KazuakiToyoura/PoNPs) to your preferred directory.

## Input files
All input files have to be prepared in the csv format. The last three are optional.

[**comp.csv**](comp.csv): Computational conditions

[**defect.csv**](defect.csv): Information on all defect species

[**layer.csv**](layer.csv): Information on all layers in a system

[**reaction.csv**](reaction.csv): Information on all interlayer and intralayer reactions

[**conc.csv**](conc.csv): Initial profiles of all defect species

[**efield.csv**](efield.csv): Initial profiles of electric field

[**spaceGrid_[layerID].csv**](spaceGrid.csv) (optional): Space grid intervals in a layer (File name is specified for each layer in layer.csv.)

[**timeGrid.csv**](timeGrid.csv) (optional): Information on the time grid (File name is specified in comp.csv.)

[**freqGrid.csv**](freqGrid.csv) (optional): Information on the frequency for impedance spectroscopy (File name is specified in comp.csv.)

## Output files
[**conc_fin.csv**](conc_fin.csv): Final profiles of all defect species (Please use this file as conc.csv for continuation.)

[**efield_fin.csv**](efield_fin.csv): Final profiles of electric field (Please use this file as conc.csv for continuation.)

[**voltage_profile.csv**](voltage_profile.csv): Time dependence of voltage between both ends

[**phi_profile.csv**](phi_profile.csv): Time dependence of electric potential profile

[**conc[defectID]_profile.csv**](conc_profile.csv): Time dependence of concentration profile of each defect species

[**partialI[defectID]_profile.csv**](partialI_profile.csv): The profile of partial current for each defect species

[**impedance.csv**](impedance.csv): Information on impedance spectrum (Output only for impedance simulations)

[**profile_[timeStep].pdf**](profile.pdf): Figures for the profiles of defect concentrations and electric potential at selected time steps. The x axis is shown in the length scale, cm.

[**profile_xid_[timeStep].pdf**](profile.pdf): Same information on profile_timeStep.pdf. The x axis is shown by space grid id.

[**impedance.pdf**](impedance.pdf): Nyquist plot (Output only for impedance simulations)

[**Bode.pdf**](Bode.pdf): Bode diagram (Output only for impedance simulations)

## Usage
Type the following command at the directory with the required six files (+ optional files).

Default names (comp.csv, defect.csv, layer.csv, reaction.csv, conc.csv, efield.csv) can be skipped.

`python [PONPS_DIR]/ponps.py --comp comp.csv --defect defect.csv --layer layer.csv --reaction reaction.csv --conc conc.csv --efield efield.csv`

## Simulation examples
Following examples can be downloaded from [the example directory](https://github.com/KazuakiToyoura/PoNPs/tree/master/examples) in the PoNPs repository.
* ### [Example01](Example01)
  A steady state under the open circuit condition (Fuel cell)

* ### [Example02](Example02)
  A steady state under a constant current condition (Fuel cell)

* ### [Example03](Example03)
  Current interrupt measurement (Fuel cell)

* ### [Example04](Example04)
  Impedance spectroscopy (Fuel cell)

* ### [Example05](Example05)
  Impedance spectroscopy of symmetric cells (Fuel electrode & Air electrode in fuel cell)

* ### [Example06](Example06)
  A steady state and impedance spectroscopy in a two-layer cell with blocking layer (Fuel cell) 

* ### [Example07](Example07)
  Symmetry cell of air electrodes in fuel cells under constant current conditions

* ### [Example08](Example08)
  Symmetry cell of fuel electrodes in fuel cells under constant current conditions

* ### [Example09](Example09)
  Fuel cell of fuel electrodes under constant current conditions

## Theoretical background
* ### [Governing_equations](Governing_equations)
* ### [Space_grid&variable_definitions](Space_grid&variable_definitions)
* ### [Time_grid](Time_grid)
* ### [Solution_of_PNP_equations](Solution_of_PNP_equations)
* ### [Impedance_spectroscopy](Impedance_spectroscopy)

## Author
Kazuaki Toyoura, PhD., Department of Mater. Sci. & Eng., Kyoto Univ.

## Collaborator
Katsuhiro Ueno, PhD., Department of Mater. Sci. & Eng., Kyoto Univ.

## License
PoNPs is under [BSD 3-Clause License](https://opensource.org/licenses/BSD-3-Clause)

