# reaction.csv
This file contains information on all intra-layer and inter-layer reactions in a given system.
Intra-layer reaction _r_ is expressed by set <b>&alpha;</b><sub>_r_</sub> of stoichiometric coefficients of all defects {&alpha;<sub>_ir_</sub>} (_i_ = 1, 2, …, _ndef_), where _ndef_ is the number of defect species. In the present definition, reactants have a negative stoichiometric coefficient, while products have a positive coefficient. The reaction rate is assumed to be proportional to the Gibbs energy change of the reaction _r_, &Delta;_G<sub>r</sub>_, under the linear response approximation, expressed as follows:

[∂_c<sub>i</sub>_/∂_t_]<sub>_r_</sub> = –&alpha;<sub>_ir_</sub>_k_<sub>intra,_r_</sub>&Delta;G<sub>_r_</sub>/_RT_ 
                                      = –&alpha;<sub>_ir_</sub>_k_<sub>intra,_r_</sub>&Sigma;<sub>_i_</sub>&alpha;<sub>_ir_</sub>&mu;&tilde;<sub>_i_</sub>(_x_,_t_)/_RT_
                                      = –&alpha;<sub>_ir_</sub>_k_<sub>intra,_r_</sub>( &Delta;_G_<sup>0</sup><sub>_r_</sub> + &Sigma;<sub>_i_</sub>&alpha;<sub>_ir_</sub>( _RT_ ln(_c<sub>i</sub>_(_x_,_t_)/[mol/cm<sup>3</sup>]) + _z<sub>i</sub>F_&phi; ) ) / _RT_,

(_R_: J/mol·K, _T_: K, &Delta;G: J/mol, _c<sub>i</sub>_: mol/cm<sup>3</sup>, _k_<sub>intra,_r_</sub>: mol/cm<sup>3</sup>·s, _F_: C/mol, &phi;: V)

where _k_<sub>intra,_r_</sub> is the reaction rate, &mu;&tilde;<sub>_i_</sub> and &mu;<sub>_i_</sub> are the electrochemical potential and chemical potential of defect _i_, respectively. &Delta;_G_<sup>0</sup><sub>_r_</sub> is the standard Gibbs energy change of reaction _r_, which is specified in **kJ/mol** in reaction.csv. For an intra-layer reaction, the electrochemical potential is equivalent to the chemical potential, because the reaction proceeds within single space elements at the same electric potential &phi;.

For an inter-layer reaction, the reactants and products can exist in the left and right layers to the interface. Therefore, the stoichiometric coefficients should be defined for both left and right layers, which are given as <b>&alpha;</b><sub>_lr_</sub> = {&alpha;<sub>_ilr_</sub>} (_i_ = 1, …, n, _l_ = _l<sub>j</sub>_, _l_<sub>_j_+1</sub>). As a result, the flux of defect _i_ on the layer _l_ side by reaction _r_, _f<sub>ijlr</sub>_, is given by a similar equation to the above one,

_f<sub>ijlr</sub>_(_x_,_t_) = –&alpha;<sub>_ilr_</sub>_k_<sub>inter,_r_</sub>( &Delta;_G_<sup>0</sup><sub>_r_</sub> + &Sigma;<sub>_i_,_j'_=_j_,_j_+1</sub>&alpha;<sub>_il<sub>j'</sub>r_</sub>( _RT_ ln(_c<sub>ij'</sub>_/[mol/cm<sup>3</sup>]) + _z<sub>i</sub>F_&phi;<sub>_j'_</sub> ) ) / _RT_.

Note that the unit of _k_<sub>inter,_r_</sub> [mol/cm<sup>2</sup>·s] is different from that of _k_<sub>intra,_r_</sub> [mol/cm<sup>3</sup>·s].

## File format
Layers in a given system are numbered from left to right including the two reservoirs. The left reservoir L is 0, the first layer is 1, and so on so forth. New line for different reactions. “#” denotes comment lines. Put each item separated by comma, i.e., the csv format.

### layer_id_L:
ID of left layer for an inter-layer reaction. Or layer ID for an intra-layer reaction.

### layer_id_R:
ID of right layer for an inter-layer reaction. Or layer ID for an intra-layer reaction, i.e., _layer_id_R_ = _layer_id_L_.

### stoichCoeff_L {&alpha;<sub>_i_</sub><sub>L</sub>}:
The set of stoichiometric coefficients of all defects in the left layer for an inter-layer reaction.

The set of stoichiometric coefficients in the layer for an intra-layer reaction.

### stoichCoeff_R {&alpha;<sub>_i_</sub><sub>R</sub>}:
The set of stoichiometric coefficients of all defects in the right layer for an inter-layer reaction.

<s>The set of stoichiometric coefficients in the layer for an intra-layer reaction, i.e., {&alpha;<sub>_i_</sub><sub>R</sub>} = {&alpha;<sub>_i_</sub><sub>L</sub>}.</s>

For an intra-layer reaction, {&alpha;<sub>_i_</sub><sub>R</sub>} is neglected. Any values are acceptable, but cannot be skipped.

### _k_ [mol/cm<sup>2</sup>s]:
The reaction rate constant.

### &Delta;_G_<sup>0</sup> [kJ/mol]:
The standard Gibbs energy change of the reaction. Note that the unit is **kJ/mol**.

## File example
<pre>
#layer_id,layer_id,alpha1,alpha2,alpha3,alpha4,alpha5,alpha1,alpha2,alpha3,alpha4,alpha5,k,DeltaG0  (Intra-layer)
1,1,-1,0,0,2,-3,0,0,0,0,0,1.0E-06,-153.124
#layer_id_L,layer_id_R,alpha1L,alpha2L,alpha3L,alpha4L,alpha5L,alpha1R,alpha2R,alpha3R,alpha4R,alpha5R,k,alphaG0  (Inter-layer)
0,1,-1,0,0,2,0,0,0,0,0,-3,1.0E-09,10.927
</pre>
