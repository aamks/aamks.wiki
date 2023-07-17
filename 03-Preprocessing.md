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
Easy mode has some default values prescribed. Switching to advanced mode allows to control all variables of the multisimulation. Variables not visible in easy mode are marked with "*" and default values are given. Moreover in easy mode one can implicitly choose some variables by setting _Building profile_. It follows the guidance of British standards and affects pre-evacuation time and some fire parameters...

**Keep in mind that default values are only literature-based suggestions and are certainly not suitable for many real-word cases. We strongly advise users to perform their own research and choose input values with full awareness.**

## General settings
### Number of simulations
### Simulation time
### Fire model
### *Dispatch evacuee mode
_Default: random._
## *Initial conditions
### *Indoor temperature
_Default: 20*C._
### *Outdoor temperature
_Default: 20*C._
### *Pressure
_Default: 1013.25 hPa._
### *Humidity
_Default: 40%._
## Building (material) parameters
## Fire safety systems
### Heat detection
### Smoke detection
### Sprinklers
### Forced ventilation
### *Evacuation signs
In terms of $C$ constant describing the visibility of evacuation signs (see section X.X CFAST User Guide).

_Default: 8._
### Alarming time
Normal distribution. Should be set to zero when alarm is instantly announced in the whole area.

_Default:_ $\bar{t_a}=0$, $\sigma_{t_a}=0$.

## Fire parameters
### *Fire area coefficient
### *Heat release rate density
_Default: depending on building type._
### *Fire growth rate
_Default: depending on building type._
### *Radiative factor
_Default: 0.35 (see section X.X of CFAST User Guide._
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

Note that all fire effluents yields are obtained from well-ventilated fire experiments. We assumed developing fire to be well-ventilated and though fully-developed fire to be ventilation-controlled. To obtain ventilation-controlled production rates we use following factors to multiply yields:

|Parameter|Ventilation-controlled coefficient|
|-------|--------------|
| $y_{Soot}$|     2.5      |
| $y_{CO}$  |     50       |
| $y_{HCN}$ |     200      |

Those values were proposed as a very rough approximation of data presented in figures 36.38-36.39 in Khan M.M. et al. _Combustion Characteristics of Materials and Generation of Fire Products_ in: Hurley M.J. et al. _SFPE Handbook of Fire Protection Engineering_, ed. 5, 2016.

User can choose either one fuel to be burning in the scenario or fuel to be chosen randomly from the databse (uniform distribution). There is also a possibility to specify user-defined fuel properties.

For further information concerning combustion model please refer to _Combustion Chemistry_ section in NIST Technical Note 1889v1
_CFAST – Consolidated Fire and Smoke Transport (Version 7) Volume 1: Technical Reference Guide_ by Peacock R.D. et al. available at: https://pages.nist.gov/cfast/manuals.html.

_Default: fuel randomly chosen for each single iteration from the database._

### *Probability of fire in _room_
The probability of fire in a compartment (CFAST-defined) is area-dependent. However, you can force AAMKS to place a fire more often in _room_ than in _corridor_ entities. Setting this parameter to 1 will result in fires in _room_ entities only and 0 will in _corridors_ only. 

_Default: 0.95._

## *Openings
### *Windows
Temperature dependent distributions of the openness level (up to 4 temperature ranges).

_Default: TABLE MISSING._

### *Other openings
Openness level of regular doors, doors with closers, doors with electrical holders, vertical ventilation openings.

_Default: TABLE MISSING._

## *Evacuees
### Density
Can vary depending on compartment type: _room_, _corridor_, _stairwell_, _hall_.

_Default: TABLE MISSING._

### Speed
Horizontal and vertical. Alpha and beta coefficients.

_Default: TABLE MISSING._

### *Pre-evacuation time
Log-normal distribution. Different for the compartment of fire origin.

_Default: depending on building type._