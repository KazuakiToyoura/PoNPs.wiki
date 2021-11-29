**PoNPs** is a numerical simulator for the one-dimensional Poisson-Nernst-Planck (1D-PNP) systems. This program numerically solves the 1D-PNP equations, to acquire the time dependences of defect concentration profiles and electric potential profile. The governing equations are the Nernst-Planck equation, the continuity equation, and Poisson’s equations as follows:

* _f<sub>i</sub>_(_x_,_t_) = –_D<sub>i</sub>_[&part;_c<sub>i</sub>_(_x_,_t_)/&part;_x_ – _z<sub>i</sub>c<sub>i</sub>_(_x_,_t_)(_F_/_RT_)_E_(_x_,_t_)] &emsp;&emsp;&emsp;&emsp;(1)

* &part;_c_<sub>_i_</sub>(_x_,_t_)/&part;_t_ = –&part;_f<sub>i</sub>_(_x_,_t_)/&part;_x_ + &Sigma;<sub>_r_</sub>[&part;_c_<sub>_i_</sub>(_x_,_t_)/&part;_t_]<sub>react,_r_</sub>&emsp;&emsp;&emsp;&emsp;(2)

* &part;_E_(_x_,_t_)/&part;_x_ = (4π/&epsilon;)&rho;(x,t) = (4π/&epsilon;)&Sigma;_<sub>i</sub>z<sub>i</sub>c<sub>i</sub>_(_x_,_t_)&emsp;&emsp;&emsp;&emsp;(3)

where _f<sub>i</sub>_(_x_,_t_) and _c<sub>i</sub>_(_x_,_t_) are the flux and concentration of defect _i_ at position _x_ and time _t_, respectively. _D<sub>i</sub>_ and _z<sub>i</sub>_ are the diffusion coefficient and valence of defect _i_, respectively. _E_(_x_,_t_) and &rho;(_x_,_t_) are the electric field and the charge density at position _x_ and time _t_, respectively. _F_, _R_, _T_, and &epsilon; are the Faraday constant, the gas constant, the absolute temperature, and the dielectric permittivity, respectively. The Poisson equation (Eq. (3)) is replaced by the expression of the displacement current equation for convenience, resulting in the following equation,

* _I_ = _F_&Sigma;_<sub>i</sub>z<sub>i</sub>f<sub>i</sub>_(_x_,_t_) + (&epsilon;/4π)&part;_E_(_x_,_t_)/&part;_t_&emsp;&emsp;&emsp;&emsp;(4)

where _I_ is the total current density, which is a setting parameter in **PoNPs**. The electric potential &phi;(_x_,_t_) at position _x_ and time _t_ vs. that at _x_ = 0 is given by

* &phi;(_x_,_t_) = –∫<sub>[0,_x_]</sub>_E_(_x_,_t_)_dx_&emsp;&emsp;&emsp;&emsp;(5)

As for the second term on the right hand of Eq. (2), i.e., intra-layer reaction term, an intra-layer reaction _r_ is expressed by set **&alpha;**_r_ of stoichiometric coefficients of all defect {&alpha;<sub>_ir_</sub>} (i = 1, …, _ndef_), where _ndef_ is the number of defect species. In the present definition, reactants have a negative stoichiometric coefficient, while products have a positive coefficient. The reaction rate is assumed to be proportional to the Gibbs energy change of the reaction _r_, &Delta;_G_<sub>_r_<sub>, under the linear response approximation, expressed as follows:
	[∂ci(x,t)/∂t]r = –irkintra,rGr/RT = –irkintra,r iir"  ̃i(x,t) / RT
= –irkintra,r ( G0r + iir( RTln(ci(x,t)/[mol/cm3]) + ziF(x,t) ) ) / RT,	(6)
	(R: J/mol·K, T: K, G0r: J/mol,ci: mol/cm3, kintra,r: mol/cm3·s)
where kintra,r is the reaction rate, "  ̃i is the electrochemical potential of defect i. G0r is the standard Gibbs energy change of reaction r, which is specified in kJ/mol in reaction.csv. For an intra-layer reaction, the electrochemical potential is equal to the chemical potential, because the reaction proceeds within single space elements at the same electric potential (x,t).
For an inter-layer reaction, the reactants and products can exist in the left and right layers to the interface position xj. Therefore, the stoichiometric coefficients should be defined for the left and right layers, lj and lj+1, which are given as lr = {ilr} (i = 1, 2, … , n, l = lj or lj+1). As a result, the flux of defect i by reaction r at position xj on the layer l side, fijlr, is given by a similar equation to Eq. (6),
fijlr(x,t) = –iljrkinter,r ( G0r + i, j’=j,j+1ilj’r( RTln(cij’/[mol/cm3]) + ziFj’ ) ) / RT.		(7)
Note that the unit of kinter,r (mol/cm2·s) is different from that of kintra,r (mol/cm3·s).

