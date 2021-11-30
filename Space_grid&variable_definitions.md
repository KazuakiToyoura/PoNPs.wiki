In **PoNPs**, the Nernst-Planck equation, the continuity equation, and Poisson’s equation are solved numerically by discretizing the space and time. 

Since the defect concentrations and electric fields can drastically change near hetero-interfaces, the space grid should be fine near both ends of each layer and rough for the bulk region. When the space grid in layer _j_ is automatically generated, an arithmetic sequence is used for the interface regions up to several times of the Debye length in layer _j_ (_n_ldebye_ times of &tau;<sub>D,_j_</sub>). &tau;<sub>D,_j_</sub> is given by (&epsilon;_<sub>j</sub>RT_/_F_<sup>2</sup>)/&Sigma;<sub>_i_</sub>_z<sub>i</sub>_<sup>2</sup>_c_<sub>_ij_,ave</sub>, where _c_<sub>_ij_,ave</sub> is the average concentration of defect _i_ in layer _j_. The Debye length is furthermore divided by several pieces (_n_elem_ldebye_ pieces) in **PoNPs**.

On the other hand, a geometric sequence is used for the bulk region, where the geometric ratio is automatically determined by specifying the length of the layer and the number of space grid in the layer. As an example, the space grid is shown in the following figure when the total number of space elements _N_ is set to be 13 with a single layer, _n_elem_ldebye_ = 2, and _n_ldebye_ = 2.

The defect concentration is defined at the middle of each space element as the average concentration in the space element. The defect concentrations at both ends are defined as c<sub>0</sub> and _c_<sub>_N_+1</sub> corresponding to the reservoirs concentrations _c_<sub>L</sub> and _c_<sub>R</sub>, respectively. On the other hand, the flux _f<sub>i</sub>_ of defect _i_, the electric potential &phi;, and the electric field _E_ are defined on the boundaries of adjacent space elements.


![spaceGrid](https://user-images.githubusercontent.com/93914342/143963672-f624b025-b214-44dc-8945-d485122ec6af.png)
