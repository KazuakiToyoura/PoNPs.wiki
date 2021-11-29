Fuel cell under constant current conditions

### SYSTEM:
RES_L | FUEL | LYTE | AIR | RES_R

### Reservoirs:
Reaction of H2, H, and e occurs on the interface between RES_L and FUEL.

Reaction of H2, H2O, VO, and e occurs on the interface between RES_L and FUEL.

*The two reactions also occur in FUEL.

Reaction of O2, VO, and hole occurs on the interface between RES_R and AIR.

*The reaction does not occur in AIR.

### Layers:
Fuel electrodes (FUEL)

Single electrolyte layer (LYTE)

Air electrodes (AIR)

### Defect species:
Proton (H), Oxygen vacancy (VO), electron (e) in FUEL

Proton (H), Oxygen vacancy (VO), hole (h) in LYTE

Oxygen vacancy (VO), hole (h) in AIR

### Thickness:
50, 100, 50 &mu;m

### Number of space elements (n_elem):
101, 201, 101 

### Input examples
* **Input1-4**:

  Constant current (_I_): 0, 10, 50, and 100 mA

  _dt_max_ is set to 1e+3.

