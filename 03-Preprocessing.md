# Initializing new multisimulation
## Adding a project
The basic instance of multisimulation is project. It basically represents project in design terms, for example the building or fire zone. For example Fire Zone no. 2 of Sleep-well Hotel on The Moon. 
## Adding a scenario
Within the project one can specify many scenarios (at least one). Those represents candidate designs for the project. For example engineer may consider three designs of corridors of exemplary Zone no. 2: with forced fire ventilation, wide but long and narrow but short - that will results in three scenarios of multisimulation.

# Creating building layout
## Drawing in A-painter
## Entities
## Hints

# Project form
Easy mode has some default values prescribed, however **is not supported at the moment**. Switching to advanced mode allows to control all variables of the multisimulation. Variables not visible in easy mode are marked with "*" and default values are given. Moreover in easy mode one can implicitly choose some variables by setting _Building profile_. It follows the guidance of British standards and affects pre-evacuation time and some fire parameters...

**Keep in mind that default values are only literature-based suggestions and are certainly not suitable for all real-word cases. We strongly advise users to perform their own research and choose input values with full awareness.**

## General settings

### Number of simulations
Number of simulations (iterations) to be performed in this scenario. More simulations can be launched in the future if necessary.

_Natural number_. 

### Simulation time
Maximum duration time of each iteration in . This time is used for fire sub-model simulations (fixed) and for evacuation simulation (can be shorter if all evacuees egressed).

_Natural number_ $[s]$.

### Fire model
Choose between zone (`CFAST`) and field (`FDS`) model or do not model fire at all (option for developers). At the moment only `CFAST` is supported.

## Fire sub-model
CFAST is used as a fire sub-model. CFAST parameters are drawn from distributions or fixed values specified by the user in the form.

Heat release rate (HRR) is time-dependent and limited with the compartment area, fire load, ventilation conditions and fire service operations (Pareto distribution or advanced "rescue" sub-model). The area of fire is also time-dependent and follows HRR function with regard to Heat Release Rate Per Unit Area (HRRPUA). Fuel to be burnt is chosen (fixed in all iterations), drawn from the set of default molecules or user-specified. Yields of fire effluents are linked to the molecule and also ventilation dependent.

Structural material properties are fixed in all iterations.

Openings' state is drawn from the Bernoulli distributions (depends on outdoor temperature for windows) and constant in the iteration. Evacuation sub-model does not affect fire sub-model. Hence, it is possible (quite common in fact) that agents use the door from fire compartment but for fire model they are constantly closed.

_more general comments and descriptions to be added_

### *Indoor temperature
Parameters of normal distribution of initial indoor temperature.

_Real numbers_ $[\degree C]$_; default: (22, 2)._

### *Outdoor temperature
Parameters of normal distribution of ambient temperature.

_Real numbers_ $[\degree C]$_; default: (10, 10)._

### *Pressure
Parameters of normal distribution of initial and ambient pressure.

_Real numbers_ $[Pa]$_; default: (101325, 1000)_

### *Humidity
Parameters of normal distribution of initial and ambient relative humidity.

_Real numbers_ $[\\%RH]$_; default: (40, 5)._

### *Materials
Material type and thickness of compartment's structural elements: walls, floor, ceiling. User can choose from three default materials: brick, concrete and gypsum. Parameters of those materials are gathered in the table below. Parameters of materials used in multisimulation can be changed in `montecarlo.cfast_mcarlo.CfastMcarlo.MATL`.
|     Name | Specific heat $[kJ/(kg\cdot K)] | Conductivity $[kJ/(kg\cdot K)] | Density $[kJ/(kg\cdot K)] | Emmisivity $[kJ/(kg\cdot K)] |
|----------|-------------------|---------------|------------------|----------------|
| Concrete |1.0|1.75|2200|      0.94|
| Brick    |0.9|0.3|       840|      0.85|
| Gypsum   |1.09|0.3|       1000|      0.85|


Thickness: _real number_ $[m]$_; default: 0.3_.

Materials: _default: `concrete`_.

### *Windows openness
Temperature dependent distributions of the openness level (up to 4 temperature ranges). Temperature domains can be defined in `min` and `max` fields. Those domains should not overlap and cover all possible outdoor temperatures. For each temperature domain two probabilities are defined - of windows opened `full`y or in `quarter` (ajar). Hence, the probability of window to be closed is one minus sum of those two and the sum of the two cannot be greater than one.

`min`, `max`: _real numbers_ $[\degree C]$.

`quarter`, `full`: _real numbers_ $\langle 0,1\rangle$.

_Default: see table below._
|     min| max | quarter | full|
|----------|-------------------|---------------|------------------|
|-99999|-5|0.05|0.01|
|-5|15|0.1|0.05|
|15|27|0.15|0.2|
|27|99999|0.2|0.3|

### *Other openings
Openness probability of regular doors (`DOOR`), doors with closers (`DCLOSER`), doors with electrical holders (`DELECTR`), vertical ventilation openings (`VVENT`).

_Real numbers; default: see table below._
|     `DELECTR`| `DCLOSER`| `DOOR`| `VVENT`|
|----------|-------------------|---------------|------------------|
|0.04|0.14|0.5|0.96|

### Heat detectors
Parameters of normal distribution of heat detectors' (HDs) temperature of activation and Response Time Index (constant). HDs are assumed to be placed in the middle of each compartment when this option is turned on. Every HD has its own set of parameters and reliability parameter defines if it operates or not.

`mean`, `sd`: _real numbers_ $[\degree C]$ _; default: None._

`RTI`: _real number_ $[\sqrt{m\cdot s}]$ _; default: None._

`reliability`: _real number_ $\langle 0,1\rangle$ _; default: None._

### Smoke detectors
Parameters of normal distribution of smoke detectors' (SDs) obscuration of activation. SDs are assumed to be placed in the middle of each compartment when this option is turned on. Every SD has its own set of parameters and reliability parameter defines if it operates or not.

`mean`, `sd`: _real numbers_ $[\\%/m]$ _; default: None._

`reliability`: _real number_ $\langle 0,1\rangle$ _; default: None._

### Sprinklers
Parameters of sprinklers' temperature of activation (normal distribution) and spray density (normal distribution) and  and Response Time Index (constant). Sprinklers are assumed to be placed in the middle of each compartment when this option is turned on. Every sprinkler has its own set of parameters and reliability parameter defines if it operates or not.

`mean`, `sd`: _real numbers_ $[\degree C]$ _; default: None._

`SprayDensity_m`, `SprayDensity_sd`: _real numbers_ $[m/s]$ _; default: None._

`RTI`: _real number_ $[\sqrt{m\cdot s}]$ _; default: None._

`reliability`: _real number_ $\langle 0,1\rangle$ _; default: None._

### NSHEVS
Activation and start-up times of forced (mechanical) ventilation system. Those values are fixed in all iterations.

_Natural numbers_ $[s]$_; default: None_


### *C constant
In terms of $C$ constant describing the visibility of evacuation signs (see section X.X CFAST User Guide).
_Natural number; default: 8._

### *Fire in 'ROOM'?
Probability of fire in a compartment (CFAST-defined). At the moment it is not area-dependent, so each compartment (or corridor) has the same probability of being the fire origin room. Setting this parameter to 1 will result in fires in 'ROOM' entities only when 0 in 'COR' only.

_real number_ $\langle 0,1\rangle$ _; default: 0.95._

### *HRRPUA
Parameters of triangular distribution of Heat Release Rate Per Unit Area. 

_Natural numbers_ $[kW/m^2]$_; default: depending on the building type._

### *Fire growth rate
Parameters of triangular distribution of Heat Release Rate Per Unit Area.

_Real numbers_ $[kW/s^2]$_; default: depending on the building type._

### *Radiative factor
_Default: 0.35 (see section 6.1 of CFAST User's Guide)._

### *Combustion chemistry settings

You can choose from variety of predefined fuels in AAMKS. They are implemented as a set of several prescribed values required by CFAST for combustion modeling: molecular formula ($C$, $H$, $O$, $N$, $Cl$ available), species yields, heat of combustion. All materials that are implemented in the software can be found in the table below (sources: Table A.39 in: Hurley M.J. et al. _SFPE Handbook of Fire Protection Engineering_, ed. 5, 2016; Purser D. _Toxic Combustion Product Yields as a Function of Equivalence Ratio and Flame Retardants in Under-Ventilated Fires: Bench-Large-Scale Comparisons_, 2016 and Stec A. and Hull R. _Fire toxicity_, 2011; McKenna S. and Hull R. _The fire toxicity of polyurethane foams_ [HCN yields]).

|     Name           | Molecular formula | $H_u$ [MJ/kg] | $y_{Soot}$ [g/g] | $y_{CO}$ [g/g] | $y_{HCN}$ [g/g] |
|--------------------|-------------------|---------------|------------------|----------------|-----------------|
| Wood       |$CH_{1.7}O_{0.72}N_{0.001}$|        17.1   |       0.015      |      0.004     |         0.126   |
| Poly(vinyl chlorine) | $C_2H_3Cl$      |        16.4   |       0.113      |      0.903     |          -      |  
| Poly(methyl methacrylate)|$C_5 H_8 O_2$|        25.2   |       0.022      |      0.010     |          -      |
| Polypropylene       |   $C_3 H_6$      |        43.4   |       0.059      |      0.024     |          -      |
| Polyethylene       |    $C_2 H_4$      |        43.6   |       0.060      |      0.024     |          -      |
| Polyurethane       |$CH_{1.2}O_{0.2}N_{0.08}$|  28     |       0.113      |      0.024     |         0.006   |
| Polystyrene        |      $C_8 H_8$    |        39.2   |       0.164      |      0.060     |          -      |
<!--| Cellulose | $C_{12} H_{20} O_{10}$     |               |                  |                |         ?       |--->

Note that all fire effluents yields are obtained from well-ventilated fire experiments. If fire reach flashover HRR (acc. to Thomas' equation) we assume it is under-ventilated and that ventilation conditions control HRR. To obtain ventilation-controlled production rates we use following factors to multiply yields:

|Parameter|Ventilation-controlled coefficient|
|-------|--------------|
| $y_{Soot}$|     2.5      |
| $y_{CO}$  |     50       |
| $y_{HCN}$ |     200      |

Those values were proposed as a very rough approximation of data presented in figures 36.38-36.39 in Khan M.M. et al. _Combustion Characteristics of Materials and Generation of Fire Products_ in: Hurley M.J. et al. _SFPE Handbook of Fire Protection Engineering_, ed. 5, 2016. Similar approximation from Stec A. and Hull R. _Fire toxicity_, 2011 results in 2-3 times lower values.

User can choose either one fuel to be burning in the scenario or fuel to be chosen randomly from the database (uniform distribution). There is also a possibility to specify user-defined fuel properties.

For further information concerning combustion model please refer to _Combustion Chemistry_ section in NIST Technical Note 1889v1
_CFAST – Consolidated Fire and Smoke Transport (Version 7) Volume 1: Technical Reference Guide_ by Peacock R.D. et al. available at: https://pages.nist.gov/cfast/manuals.html.

_Default: fuel randomly chosen for each single iteration from the database._

### Molecule
Stochiometric coefficients of elements in user-defined fuel molecule formula. To be used when `Fuel` is set to _user_.

_Real numbers_ $\geq 0$

### Heat of combustion
Parameters of normal distribution of heat of combustion of user-defined fuel. To be used when `Fuel` is set to _user_.

_Real number_ $>0$ $[MJ/kg]$

### Yields
Parameters of normal distributions of fire effluents yields (oot, $CO$ and $HCN$) of user-defined fuel. To be used when `Fuel` is set to _user_.

_Real numbers_ $\geq 0$ $[g/g]$

### Fire load
Parameters of log-normal distribution of fire load **density**. Divided to 'ROOM' and other comparments ('COR', 'HALL', 'STAI').

_Real numbers_ $\geq 0$ $[MJ/m^2]$


## Evacuation sub-model

### *Dispatch evacuee mode
Evacuees can be dispatched in 
_Default: random._

### *Alarming time
Normal distribution. Should be set to zero when alarm is instantly announced in the whole area.

_Default:_ $\bar{t_a}=0$, $\sigma_{t_a}=0$.

### *Pre-evacuation time
Log-normal distribution of pre-evacuation time. 

_Real numbers_ $[s]$_; default: depending on building type._

### *Pre-evacuation time in fire origin
Log-normal distribution of pre-evacuation time in the compartment of fire-origin. 

_Real numbers_ $[s]$_; default: (15, 5)._

### *Horizontal speed
Parameters of normal distribution of the default horizontal speed of an agent. 

_Real numbers_ $[cm/s]$_; default: (120, 20)._

### *Vertical speed
Parameters of normal distribution of the default vertical speed of an agent. 

_Real numbers_ $[cm/s]$_; default: (120, 20)._

### *Alpha speed
Parameters of normal distribution of alpha speed coefficient. This parameter is used to reduce speed in smoke. 

_Real numbers; default: (0.706, 0.069)._

### *Beta speed
Parameters of normal distribution of beta speed coefficient. This parameter is used to reduce speed in smoke. 

_Real numbers; default: (-0.057, 0.015)._

### Density
Average occupants density in different types of compartments: 'ROOM', 'COR', 'STAI', 'HALL'.

_Real numbers; default: see table below._
|     `ROOM`| `COR`| `STAI`| `HALL`|
|----------|-------------------|---------------|------------------|
|0.33|0.05|0.05|0.05|


## Rescue sub-model
### Model
Models of different complexity can be chosen. The default one (0) is simple model where extinguishing operations are implicitly taken into account with reducing fire area acc. to Pareto distribution [ref required]. The other option (1) is complex model introducing water application by firefighters in a direct way [Kuziora 2023].

_Default: Pareto simple model (0)_

### Pareto fire area
Parameters of Pareto distribution of fire area.

_Real numbers_ $[m^2]$_; default: b=0.668, scale=0.775_

### Transmission
How Fire Service is informed about the fire. Phone call (1) or automatic signal transmission from FACP (0). 

_Default: phone call (0)._

### Times
Set of times parameters of fire scenario. To be set only when Kuziora's model is used.

`detection` - time from fire initiation to the detection. Its not related to the CFAST devices activation because rescue sub-model is used to create CFAST input HRR curve.

`T1` - confirmation time for security (_I'm aware of the alarm_).

`T2` - confirmation of the fire event (_There's really a fire there_).

`processing` - time for processing the alarm at dispatch center.

### Fire Unit
Distances from the nearest Fire Units. User should define distances to two nearest units.

_Real numbers_ $>0\ [km]$.

### Firehoses
Parameters of firehoses' system used by the model to calculate pressure loss along the hoses.

_Real numbers_ $>0\ [m]$.

### Nozzles
Time intervals (each calculated from fire unit arrival) required for setting up subsequent fire nozzles operating. Put $-1$ value if nozzle will never be ready.

_Real numbers_ $>0\ [s]$.


