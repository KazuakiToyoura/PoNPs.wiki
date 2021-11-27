# Welcome to PoNPs!
**PoNPs** is a Numerical simulator for the one-dimensional Poisson-Nernst-Planck (1D-PNP) systems. The 1D-PNP equations are numerically solved, to acquire the time dependences of charge-carrier concentration profiles and electric potential (or electric field) profile. A steady state (constant current), a transition process from a steady state to another, and an impedance spectrum can be analyzed. The diffusion coefficients of all charge carriers should be specified for each of multiple layers. In addition, the rate constants and standard Gibbs energy changes of inter-layer and intra-layer reactions should also be specified. Both ends of a given system contact reservoirs of charge carriers, where the concentration of each charge carrier is constant at a given value.
Since **PoNPs** was written for all-solid-state systems, charge carriers are hereafter called defects in crystals. This code is applicable to any systems including charge-neutral defects and/or liquid and gas phases in principle, although the convection cannot be treated.
**PoNPs** was written by Kazuaki Toyoura. Dr. Katsuhiro Ueno has great contribution to the code development with many bug reports and fruitful discussions based on electrochemistry and defect chemistry. The following paper is referred for writing this code, and several advanced features are newly added in **PoNPs**.

T. R. Brumleve and R. P. Buck, Numerical solution of the Nernst-Planck and Poisson equation system with applications to membrane electrochemistry and solid state physics, Journal of Electroanalytical Chemistry and Interfacial Electrochemistry 90, 1-31 (1978).


![PoNPs_image1](https://user-images.githubusercontent.com/93914342/143585220-3ca84206-21a6-49ce-a096-33890d899cf2.png)


# Documentation
## Programming language
Python 3.x (installed through [anaconda](https://www.anaconda.com/products/individual))

Imported modules in PoNPs: numpy, scipy, matplotlib, argparse, copy, datetime, os, sys

## Input files
All input files have to be prepared in the csv format. The last three are optional.

comp.csv: Computational conditions

**defect.csv**: Information on all defect species

**layer.csv**: Information on all layers in a system

**reaction.csv**: Information on all interlayer and intralayer reactions

**conc.csv**: Initial profiles of all defect species

**efield.csv**: Initial profiles of electric field

**spaceGrid_layerID.csv** (optional): Space grid intervals in a layer (File name is specified for each layer in layer.csv.)

**timeGrid.csv** (optional): Information on the time grid (File name is specified in comp.csv.)

**freqGrid.csv** (optional): Information on the frequency for impedance spectroscopy (File name is specified in comp.csv.)
