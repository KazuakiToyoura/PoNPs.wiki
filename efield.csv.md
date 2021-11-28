The input file for initial profile of electric field. “#” denotes comment lines. Put the electric field profile [V/cm] separated by comma (the csv format). The electric field is here defined on every boundary between adjacent space elements including the two reservoirs at both ends. Therefore, the number of electric fields have to be greater than the total number of space elements of all layers by one. If efield.csv is insufficient, the initial electric field is set to zero at all positions.

## File example
<pre>
# Electric field in each element
0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0
</pre>