In **PoNPs**, the concentration profiles of defect species and electric field profiles in the steady state should be prepared, prior to impedance simulations. Impedance simulations in this code are equivalent to the time evolution simulation with a small perturbation current &delta;_I_. The impedance _Z_(&omega;)* = _Z_<sub>re</sub>(&omega;) + _i_ _Z_<sub>im</sub>(&omega;) can therefore be estimated by Fourier transformation of the voltage-time response to the perturbation. Using cell voltage _V_(&omega;)* = _V_<sub>re</sub>(&omega;) + _iV_<sub>im</sub>(&omega;), the impedance is given by
* _Z_<sub>re</sub>(&omega;) = – _V_<sub>im</sub>(&omega;) &omega; / &delta;_I_
* _Z_<sub>im</sub>(&omega;) = _V_<sub>re</sub>(&omega;) &omega; / &delta;_I_
* _V_<sub>re</sub>(&omega;) = ∫<sub>[0,∞]</sub> (_V_(_t_) – _V_(∞)) cos&omega;_t_ _dt_
* _V_<sub>im</sub>(&omega;) = –∫<sub>[0,∞]</sub> (_V_(_t_) – _V_(∞)) sin&omega;_t_ _dt_ – (_V_(∞) – _V_(0)) / &omega;

The integral terms in _V_<sub>re</sub>(&omega;) and _V_<sub>im</sub>(&omega;) are considered as the summation of individual time intervals &Delta;_V<sub>k</sub>_ (_k_ = 1, ..., _n_timeSteps_) in the specified time grid, as follows:
* _V_<sub>re</sub>(&omega;) = &Sigma;<sub>_k_</sub> &Delta;_V_<sub>re,_k_</sub>
* &Delta;_V_<sub>re,_k_</sub> = [(_V_(_t<sub>k</sub>_) – _V_(_t_<sub>_k_-1</sub>))/(_t<sub>k</sub>_ – _t_<sub>_k_-1</sub>)] [cos&omega;_t<sub>k</sub>_ – cos&omega;_t_<sub>_k_-1</sub>] / &omega;<sup>2</sup>

&emsp;&emsp;&emsp;&emsp;&emsp; + [ (_V_(_t<sub>k</sub>_)–_V_(∞))sin&omega;_t_<sub>k</sub> – (_V_(_t_<sub>_k_-1</sub>)–_V_(∞))sin&omega;_t_<sub>_k_-1</sub> ] / &omega;

* _V_<sub>im</sub>(&omega;) = &Sigma;<sub>_k_</sub> &Delta;_V_<sub>im,_k_</sub> – (_V_(∞) – _V_(0)) / &omega;
* &Delta;_V_<sub>im,_k_</sub> = [(_V_(_t<sub>k</sub>_) – _V_(_t_<sub>_k_-1</sub>))/(_t<sub>k</sub>_ – _t_<sub>_k_-1</sub>)] [sin&omega;_t<sub>k</sub>_ – sin&omega;_t_<sub>_k_-1</sub>] / &omega;<sup>2</sup> 

&emsp;&emsp;&emsp;&emsp;&emsp; - [ (_V_(_t<sub>k</sub>_)–_V_(∞))cos&omega;_t_<sub>k</sub> – (_V_(_t_<sub>_k_-1</sub>)–_V_(∞))cos&omega;_t_<sub>_k_-1</sub> ] / &omega;
