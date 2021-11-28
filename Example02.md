A steady state under a constant current condition

### System:
Fuel cell: RES_L | LYTE | RES_R

### Layer:
Single layer electrolyte (LYTE)

### Left reservoir:
fuel electrode (RES_L)

### Right reservoir:
air electrode (RES_R)

### Defect species:
Proton (H), Oxygen vacancy (VO), hole (h)

### Layer thickness:
100 &mu;m

### Number of space elements (n_elem):
101 or 201

### Input examples
* **Input1-_n_elem_**

   _n_elem_: 101
  
  _I_ : 100 mA

  Initial conditions: Use the steady state in Example01

* **Input2-_n_elem_**

  _n_elem_: 101, 201
  
  _I_: 300 mA

  Initial conditions: Use the steady states in Example01
  
  In the case of _n_elem_ = 101, several concentrations are zero, and the simulation is aborted.
