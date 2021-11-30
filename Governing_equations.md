**PoNPs** is a numerical simulator for the one-dimensional Poisson-Nernst-Planck (1D-PNP) systems. This program numerically solves the 1D-PNP equations, to acquire the time dependences of defect concentration profiles and electric potential profile. The governing equations are the Nernst-Planck equation, the continuity equation, and Poisson’s equation as follows:

* _f<sub>i</sub>_(_x_,_t_) = –_D<sub>i</sub>_[&part;_c<sub>i</sub>_(_x_,_t_)/&part;_x_ – _z<sub>i</sub>c<sub>i</sub>_(_x_,_t_)(_F_/_RT_)_E_(_x_,_t_)] &emsp;&emsp;&emsp;&emsp;(1)

* &part;_c_<sub>_i_</sub>(_x_,_t_)/&part;_t_ = –&part;_f<sub>i</sub>_(_x_,_t_)/&part;_x_ + &Sigma;<sub>_r_</sub>[&part;_c_<sub>_i_</sub>(_x_,_t_)/&part;_t_]<sub>_r_</sub>&emsp;&emsp;&emsp;&emsp;(2)

* &part;_E_(_x_,_t_)/&part;_x_ = (4π/&epsilon;)&rho;(_x_,_t_) = (4π/&epsilon;)&Sigma;_<sub>i</sub>z<sub>i</sub>c<sub>i</sub>_(_x_,_t_)&emsp;&emsp;&emsp;&emsp;(3)

where _f<sub>i</sub>_(_x_,_t_) and _c<sub>i</sub>_(_x_,_t_) are the flux and concentration of defect _i_ at position _x_ and time _t_, respectively. _D<sub>i</sub>_ and _z<sub>i</sub>_ are the diffusion coefficient and valence of defect _i_, respectively. _E_(_x_,_t_) and &rho;(_x_,_t_) are the electric field and the charge density at position _x_ and time _t_, respectively. _F_, _R_, _T_, and &epsilon; are the Faraday constant, the gas constant, the absolute temperature, and the dielectric permittivity, respectively.

The Poisson equation (Eq. (3)) is replaced by the expression of the displacement current equation for convenience, resulting in the following equation,

* _I_ = _F_&Sigma;_<sub>i</sub>z<sub>i</sub>f<sub>i</sub>_(_x_,_t_) + (&epsilon;/4π)&part;_E_(_x_,_t_)/&part;_t_&emsp;&emsp;&emsp;&emsp;(4)

where _I_ is the total current density, which is a setting parameter in **PoNPs**. The electric potential &phi;(_x_,_t_) at position _x_ and time _t_ vs. that at _x_ = 0 is given by

* &phi;(_x_,_t_) = –∫<sub>[0,_x_]</sub>_E_(_x_,_t_)_dx_&emsp;&emsp;&emsp;&emsp;(5)


As for the second term on the right hand of Eq. (2), i.e., intra-layer reaction term, an intra-layer reaction _r_ is expressed by set **&alpha;**<sub>_r_</sub> of stoichiometric coefficients of all defect {&alpha;<sub>_ir_</sub>} (i = 1, …, _n_<sub>def</sub>), where _n_<sub>def</sub> is the number of defect species. In the present definition, reactants have a negative stoichiometric coefficient, while products have a positive coefficient. The reaction rate is assumed to be proportional to the Gibbs energy change of the reaction _r_, &Delta;_G_<sub>_r_</sub>, under the linear response approximation, expressed as follows:

* [&part;_c_<sub>_i_</sub>/&part;_t_]<sub>_r_</sub> = –&alpha;<sub>_ir_</sub>_k_<sub>intra,_r_</sub>&Delta;_G<sub>r</sub>_/_RT_ = –&alpha;<sub>_ir_</sub>_k_<sub>intra,_r_</sub>&Sigma;<sub>_i_</sub>&alpha;<sub>_ir_</sub>_&#361;<sub>i</sub>_(_x_,_t_) / _RT_

&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp; = –&alpha;<sub>_ir_</sub>_k_<sub>intra,_r_</sub> ( &Delta;_G<sup>0</sup><sub>r</sub>_ + &Sigma;<sub>_i_</sub>&alpha;<sub>_ir_</sub>(_RT_ ln(_c_<sub>_i_</sub>(_x_,_t_)/[mol/cm<sup>3</sup>]) + _z<sub>i</sub>F_&phi;(_x_,_t_) ) ) / _RT_&emsp;&emsp;&emsp;&emsp;(6)

&emsp;&emsp;(_R_: J/mol·K, _T_: K, &Delta;_G<sup>0</sup><sub>r</sub>_: J/mol, _c<sub>i</sub>_: mol/cm<sup>3</sup>, _k_<sub>intra,_r_</sub>: mol/cm<sup>3</sup>·s)

where _k_<sub>intra,_r_</sub> is the reaction rate, _&#361;<sub>i</sub>_(_x_,_t_) is the electrochemical potential of defect _i_. &Delta;_G<sup>0</sup><sub>r</sub>_ is the standard Gibbs energy change of reaction _r_, which is specified in **kJ/mol** in reaction.csv. For an intra-layer reaction, the electrochemical potential is equal to the chemical potential, because the reaction proceeds within single space elements at the same electric potential &phi;(_x_,_t_).

For an inter-layer reaction, the reactants and products can exist in the left and right layers to the interface position _x<sub>j</sub>_. Therefore, the stoichiometric coefficients should be defined for the left and right layers, _l<sub>j</sub>_ and _l_<sub>_j_+1</sub>, which are given as **&alpha;**<sub>_lr_</sub> = {&alpha;<sub>_ilr_</sub>} (i = 1, …, _n_; _l_ = _l<sub>j</sub>_, _l_<sub>_j_+1</sub>). As a result, the flux of defect _i_ by reaction _r_ at position _x<sub>j</sub>_ on the layer _l_ side, _f<sub>ijlr</sub>_, is given by a similar equation to Eq. (6),

* _f<sub>ijlr<sub>_(_x_,_t_) = –&alpha;<sub>_il<sub>j</sub>r_</sub>_k_<sub>inter,_r_</sub> ( &Delta;_G<sup>0</sup><sub>r</sub>_ + &Sigma;<sub>_i_, _j’_=_j_,_j_+1</sub>&alpha;<sub>_il<sub>j</sub>r_</sub>(_RT_ ln(_c<sub>ij’</sub>_/[mol/cm<sup>3</sup>]) + _z<sub>i</sub>F_&phi;<sub>_j’_</sub> ) ) / _RT_ &emsp;&emsp;&emsp;&emsp;(7)

Note that the unit of _k_<sub>inter,_r_</sub> (mol/cm<sup>2</sup>·s) is different from that of _k_<sub>intra,_r_</sub> (mol/cm<sup>3</sup>·s).

