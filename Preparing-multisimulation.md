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

You can choose from variety of predefined fuels in AAMKS. They are implemented as a set of several prescribed values required by CFAST for combustion modeling: molecular formula ($C$, $H$, $O$, $N$, $Cl$ available), species yields (pre and post flashover), heat of combustion. All materials that are implemented in the software can be found in the table (sources: ...).

|     Name           | Molecular formula | $H_u$ [MJ/kg] | $y_{Soot}$ [g/g] | $y_{CO}$ [g/g] | $y_{HCN}$ [g/g] |
|--------------------|-------------------|---------------|------------------|----------|-----------|
| Cellulose | $C_{12} H_{20} O_{10}$     |            |          |           |           |
| Poly(vinyl chlorine) | $C_2H_3Cl$      |            |          |           |           |  
| Poly(methyl methacrylate)|$C_5 H_8 O_2$|            |          |           |           |
| Polypropylene       |   $C_3 H_6$      |            |          |           |           |
| Polyethylene       |    $C_2 H_4$      |            |          |           |           |
| Polyurethane       |                   |            |          |           |           |
| Polystyrene        |      $C_8 H_8$    |            |          |           |           |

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