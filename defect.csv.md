# defect.csv

“#” denotes comment lines. Put each item separated by comma. New line for different defect species.
Immobile defect species are not necessary, even if it is necessary for charge compensation in the system.
DefectName: Name of defect species.
z: valence of the defect species.
cL [mol/cm3]: Defect concentration in reservoir at the left end.
cR [mol/cm3]: Defect concentration in reservoir at the right end.
cLB [mol/cm3]: Lower bound for Defect concentration.
When some defect concentrations become lower than cLB during the NR process, the low concentrations are replaced by cLB. Any defect concentration should be positive, because the reaction rate is proportional to log c. When warning on this replacement is output in the log file, simulation results should be checked carefully. The simulation conditions have to be tuned in such cases.
cUB [mol/cm3]: Upper bound for Defect concentration.
When some defect concentrations become higher than cUB during the NR process, the high concentrations are replaced by cUB. Note that defect concentrations can become more than the total number of defect sites. When warning on this replacement is output in the log file, simulation results should be checked carefully. The simulation conditions have to be tuned in such cases.
D [cm2/s]：Diffusion coefficients in individual layers. Put each value separated by comma.

(Example)
#defectName,z,cL[mol/cm3],cR[mol/cm3],cLB[mol/cm3],cUB[mol/cm3],D1[cm2/s],D2[cm2/s],...
H,1,0.003391557,0.003391557,0.0,0.066225165,4.05E-07
VO,2,0.000511727,0.000511727,0.0,0.066225165,3.62E-09
h,1,3.19E-11,3.19E-11,0.0,0.066225165,1.30E-06
#Y,-1,0.004415011,0.004415011,0.0,0.066225165,0.0     # Immobile
