# defect.csv
Input file for information on defect species (charge carriers) in the csv format. New line for different defect species. “#” denotes comment lines. Immobile defect species are not necessary, even if it is necessary for charge compensation in the system.
### DefectName:
Name of defect species.
### z:
valence of the defect species.
### cL [mol/cm<sup>3</sup>]:
Defect concentration in reservoir at the left end.
### cR [mol/cm<sup>3</sup>]:
Defect concentration in reservoir at the right end.
### cLB [mol/cm<sup>3</sup>]:
Lower bound for Defect concentration. When some defect concentrations become lower than _cLB_ during the NR process, the low concentrations are replaced by _cLB_. Any defect concentration should be positive, because the reaction rate is proportional to log c. When warning on this replacement is output in the log file, simulation results should be checked carefully. The simulation conditions have to be tuned in such cases.
### cUB [mol/cm<sup>3</sup>]:
Upper bound for Defect concentration. When some defect concentrations become higher than _cUB_ during the NR process, the high concentrations are replaced by _cUB_. Note that defect concentrations can become more than the total number of defect sites. When warning on this replacement is output in the log file, simulation results should be checked carefully. The simulation conditions have to be tuned in such cases.
### D [cm2/s]:
Diffusion coefficients in individual layers. Put each value separated by comma.

## File example
<pre>
#defectName,z,cL[mol/cm3],cR[mol/cm3],cLB[mol/cm3],cUB[mol/cm3],D1[cm2/s],D2[cm2/s],...
H,1,0.003391557,0.003391557,0.0,0.066225165,4.05E-07
VO,2,0.000511727,0.000511727,0.0,0.066225165,3.62E-09
h,1,3.19E-11,3.19E-11,0.0,0.066225165,1.30E-06
#Y,-1,0.004415011,0.004415011,0.0,0.066225165,0.0     # Immobile, not necessary
</pre>