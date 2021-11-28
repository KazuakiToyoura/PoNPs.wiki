# reaction.csv
This file contains information on all intra-layer and inter-layer reactions in a given system.
Intra-layer reaction _r_ is expressed by set <b>&alpha;</b><sub>_r_</sub> of stoichiometric coefficients of all defects {&alpha;<sub>_ir_</sub>} (_i_ = 1, 2, …, _ndef_), where _ndef_ is the number of defect species. In the present definition, reactants have a negative stoichiometric coefficient, while products have a positive coefficient. The reaction rate is assumed to be proportional to the Gibbs energy change of the reaction _r_, &Delta;_G<sub>r</sub>_, under the linear response approximation, expressed as follows:

[∂_c<sub>i</sub>_/∂_t_]<sub>_r_</sub> = –&alpha;<sub>_ir_</sub>_k_<sub>intra,_r_</sub>&Delta;G<sub>_r_</sub>/_RT_ 
                                      = –&alpha;<sub>_ir_</sub>_k_<sub>intra,_r_</sub>&Sigma;<sub>_i_</sub>&alpha;<sub>_ir_</sub>&mu;&tilde;<sub>_i_</sub>(_x_,_t_)/_RT_
                                      = –&alpha;<sub>_ir_</sub>_k_<sub>intra,_r_</sub>( &Delta;_G_<sup>0</sup><sub>_r_</sub> + &Sigma;<sub>_i_</sub>&alpha;<sub>_ir_</sub>( _RT_ ln(_c<sub>i</sub>_(_x_,_t_)/[mol/cm<sup>3</sup>]) + _z<sub>i</sub>F_&phi; ) )/_RT_,

(_R_: J/mol·K, _T_: K, &Delta;G: J/mol, _c<sub>i</sub>_: mol/cm<sup>3</sup>, _k_<sub>intra,_r_</sub>: mol/cm<sup>3</sup>·s, _F_: C/mol, &phi;: V)

where _k_<sub>intra,_r_</sub> is the reaction rate, &mu;&tilde;<sub>_i_</sub> and &mu;<sub>_i_</sub> are the electrochemical potential and chemical potential of defect _i_, respectively. &Delta;_G_<sup>0</sup><sub>_r_</sub> is the standard Gibbs energy change of reaction _r_, which is specified in **kJ/mol** in reaction.csv. For an intra-layer reaction, the electrochemical potential is equivalent to the chemical potential, because the reaction proceeds within single space elements at the same electric potential &phi;.

For an inter-layer reaction, the reactants and products can exist in the left and right layers to the interface. Therefore, the stoichiometric coefficients should be defined for both left and right layers, which are given as jr = {ilr} (i = 1, 2, … , n, l = lj and lj+1). As a result, the flux of defect i on the layer l side by reaction r, fijlr, is given by a similar equation to the above one,
fijlr(x,t) = –ilrkinter,r ( G0r + i, j’=j,j+1ilj’r( RTln(cij’/[mol/cm3]) + ziFj’ ) ) / RT.
Note that the unit of kinter,r, mol/cm2·s, is different from that of kintra,r, mol/cm3·s.

[File format]
Layers in a system are numbered from left to right including the two reservoirs. The left reservoir L is 0, the first layer is 1, and so on. “#” denotes comment lines. Put each item separated by comma. New line for different reactions.
layer_id_L: ID of left layer for an interlayer reaction. Or layer ID for an intralayer reaction.
layer_id_R: ID of right layer for an interlayer reaction. Or layer ID for an intralayer reaction, i.e., = layer_id_L.
stoichCoeff_L {iL}: The set of stoichiometric coefficients of all defects in the left layer for an interlayer reaction.
The set of stoichiometric coefficients in the layer for an intralayer reaction.
stoichCoeff_R {iR}: The set of stoichiometric coefficients of all defects in the right layer for an interlayer reaction.
The set of stoichiometric coefficients in the layer for an intralayer reaction, i.e., = {iL}.
k [mol/cm2s]: The reaction rate constant.
G0 [kJ/mol]: The standard Gibbs energy change of the reaction. Note that the unit is kJ/mol.

(Example)
#layer_id,layer_id,1,2,3,4,5,1,2,3,4,5,k,G0  (Intralayer)
1,1,-1,0,0,2,-3,-1,0,0,2,-3, 1.0E-06,-
#layer_id_L,layer_id_R,1L,2L,3L,4L,5L,1R,2R,3R,4R,5R,k,G0  (Interlayer)
0,1,-1,0,0,2,0,0,0,0,0,-3,1.0E-09,
