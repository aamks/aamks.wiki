**WIKI PAGES ARE CURRENTLY UNDER DEVELOPMENT**

# Initializing new multisimulation
## Adding a project
The basic instance of multisimulation is a project. It basically represents project in design terms,
for example a building or a fire zone. For example *Fire Zone no. 2 of Sleep-well Hotel on The Moon*. 
## Adding a scenario
Within the project one can specify many scenarios (at least one). Those represents candidate designs
for the project. For example engineer may consider three designs of corridors of exemplary *Zone no. 2*:
with mechanical fire ventilation, wide but long and narrow but short - that will results in three scenarios
of multisimulation.

Note that scenarios within one project can be then postprocessed together and easily compared. There is
no such an option for different projects in AAMKS postprocess framework. One can achive it, however, on
his/her own with raw data.

# Creating building layout
## Drawing in A-painter
Choose the entity you want to draw. Most of them has rectangular shape. You can use keyboard shortcuts 
(lowercase letters in the left of each button), i.e. hit `r` to activate drawing ROOM entities. Note that
A-painter use centimeters as length unit. Stick to the positive part of coordinates system and no, two
 minuses do not result in plus :). Use `Help` in the upper right corner to learn more.

There are four types of entities that are available to agents to walk on: ROOM, COR, HALL and STAI. Although those types serves different purposes in fire simulation they are all the same in evacuation environment. Basically, navigational mesh (navmesh) is created within those entities. They can be connected with different types of DOOR entities (the only difference is the probability of being open in fire simulation) or HOLE entities (constantly open). Any obstacles or reserved areas should be subtracted from the navmesh with OBST entity. Keep in mind that in the distance of 0.3 m from each entity boundary there is a reserved area. Hence agents will not be able to walk right next to the wall or obstacle - they will always keeps this 0.3 m distance from navmesh boundaries. Remember not to draw too narrow corridors or isthmuses.


## Entities
|Entity|Key|Name|Comment|
|------|---|----|-------|
|ROOM|r|Room|Basic compartment for fire and evacuation sub-models|
|COR|c|Corridor|Like room but with one dimension much larger than the other|
|DOOR|d|Door|Regular door|
|HOLE|z|Hole|Hole in the compartment boundary|
|WIN|w|Window|Window|
|STAI|s|Staircase|Staircase stretching through many floors|
|HALL|a|Hall|Compartment stretching through many floors, agents can move only on its base|
|DCLOSER|q|Door|Door with automatic closer|
|DELECTR|e|Door|Door with electromagnetic holder and closer|
|OBST|o|Obstacle|Obstacle for agents|
|VVENT|b|Vent|Natural ventilation opening|
|MVENT|m|Fan|Mechanical ventilation fan|
|EVACUEE|f|Evacuee|Specify deterministic location of occupants|
|FLOOR_TELEPORT|k|Teleport|Entity moving agents to the floor beneath|
|FIRE|y|Fire|Specify deterministic location of a fire|

### Room
Basic compartment for fire and evacuation sub-models. Should have at least one exit (door or hole). In CFAST this is `&COMP` entity.

|Parameter|Unit|Default|Description|
|-|-|-|-|
|`z`|$cm$|floor height|Boundaries of entity on vertical axis.|
|`enter`|-|yes|Is this room available for agents to evacuate.|
|`density`|$pers/m^2$|auto|Density of occupants in this entity. When `auto` values are drawn from the form.|

### Corridor
Long but narrow compartment for fire and evacuation sub-models. Should have at least one exit (door or hole). In CFAST this is `&COMP` entity with `HALL=.TRUE.`. Some fire statistics (maximum temperature, minimum visibility, minimum neutral plane elevation) are gathered for those entities separately.

|Parameter|Unit|Default|Description|
|-|-|-|-|
|`z`|$cm$|floor height|Boundaries of entity on vertical axis.|
|`enter`|-|yes|Is this room available for agents to evacuate.|
|`density`|$pers/m^2$|auto|Density of occupants in this entity. When `auto` values are drawn from the form.|

### Door
Opening that is always available in evacuation sub-model. In fire sub-model the probability of being open is taken from the form for different types of door (regular, with automatic closers and with electromagnetic holders).

|Parameter|Unit|Default|Description|
|-|-|-|-|
|`z`|$cm$|floor base, +200|Boundaries of entity on vertical axis.|
|`exit`|-|auto|`auto` - door known for all occupants, `primary` - door known for many occupants, `secondary` - door known for personnel only.|
### Hole
Constantly open, in both fire and evacuation sub-models, opening.

|Parameter|Unit|Default|Description|
|-|-|-|-|
|`z`|$cm$|floor height|Boundaries of entity on vertical axis.|
### Window
Opening that can be closed, partially open or fully open. Probabilities of each openness state are dependent on exterior temperature and defined in the form.

|Parameter|Unit|Default|Description|
|-|-|-|-|
|`z`|$cm$|floor base +100, +250|Boundaries of entity on vertical axis.|
### Staircase
Rectangular entity modeling staircase. In CFAST this is `&COMP` entity with `SHAFT=.TRUE.`.

|Parameter|Unit|Default|Description|
|-|-|-|-|
|`z`|$cm$|floor height|Boundaries of entity on vertical axis.|
|`enter`|-|yes|Is this room available for agents to evacuate.|
|`density`|$pers/m^2$|auto|Density of occupants in this entity. When `auto` values are drawn from the form.|

### Hall
Rectangular entity modeling compartments stretching through many floors, for example atria. In CFAST this is `&COMP` entity. Evacuees are allowed to travel only on the base of this entity. 

|Parameter|Unit|Default|Description|
|-|-|-|-|
|`z`|$cm$|floor height|Boundaries of entity on vertical axis.|
|`enter`|-|yes|Is this room available for agents to evacuate.|
|`density`|$pers/m^2$|auto|Density of occupants in this entity. When `auto` values are drawn from the form.|

### Obstacle
Obstacle for agents. Used for modeling fittings or other objects disrupting evacuation process.

|Parameter|Unit|Default|Description|
|-|-|-|-|
|`z`|$cm$|floor height|Boundaries of entity on vertical axis.|

### Vent
Natural ventilation opening. It is placed on the ceiling of the compartment. Probability of openness is defined in the form.

|Parameter|Unit|Default|Description|
|-|-|-|-|
|`z`|$cm$|ceiling -4, +4|Boundaries of entity on vertical axis.|

### Staircase
Rectangular entity modeling staircase. In CFAST this is `&COMP` entity with `SHAFT=.TRUE.`.

|Parameter|Unit|Default|Description|
|-|-|-|-|
|`z`|$cm$|floor height|Boundaries of entity on vertical axis.|
|`enter`|-|yes|Is this room available for agents to evacuate.|
|`density`|$pers/m^2$|auto|Density of occupants in this entity. When `auto` values are drawn from the form.|

### Fan

### Evacuee
Deterministically placed evacuee. This location is his initial position in every iteration.

_No extra parameters._

### Teleport
Triangular entity moving agents to the floor beneath. Agents are heading to the triangle base and when they are close (50 px or less) they are moved to the lower floor with translation to the triangle tip.

|Parameter|Unit|Default|Description|
|-|-|-|-|
|`z`|$cm$|floor height|Boundaries of entity on vertical axis.|

### Fire
Deterministically placed fire. This room is room of fire origin in every iteration. Also fire area is taken from this entity.


## Hints
### Staircase example

Floor 0 (with final exit):

<img src="https://github.com/aamks/aamks/assets/27781986/52deb4b8-8572-4bed-a412-a363d33c7de3" width=200>

Upper floors (> 0):

<img src="https://github.com/aamks/aamks/assets/27781986/33bebeb0-1504-4a4c-a6cc-761cf8463d6a" width=200>

Remember that when producing navigational mesh (space available for agents to walk on) we introduce approx. 40 cm 
margin from obstacles. walls etc. It is due to avoid agents stuck in too narrow corridors, for example. Hence, if
you want to use `FLOOR_TELEPORT` remember to left approx. 50 cm from obstacle to `FLOOR_TELEPORT` base.

<img src="https://github.com/aamks/aamks/assets/27781986/90ae4660-c86a-45f1-8370-355a577529d8" width=200>

# Project form
Easy mode has some default values prescribed. Switching to advanced mode allows to control all variables of the
 multisimulation. Variables not visible in easy mode are marked with "*" and default values are given. Moreover in 
easy mode one can implicitly choose some variables by setting _Building profile_. It follows the guidance of
 British standards and affects distributions of pre-evacuation time, fire growth rate and heat release rate density. 

*Keep in mind that default values are only literature-based suggestions and are certainly not suitable for all
 real-word cases. We strongly advise users to perform their own research and choose input values with full 
awareness.*

## General settings

### Number of simulations
Number of simulations (iterations) to be performed in this scenario. More simulations can be launched in the future if necessary.

_Natural number_. 

### Simulation time
Maximum duration time of each iteration. This time is used for fire sub-model simulations (fixed) and for
evacuation simulation (can be shorter if all evacuees egressed).

_Natural number_ $[s]$.

### Fire model
Choose between zone (`CFAST`) and field (`FDS`) model or do not model fire at all (option for developers).
 At the moment only `CFAST` is supported.

## Fire sub-model
CFAST is used as a fire sub-model. CFAST parameters are drawn from distributions or fixed values specified by
 the user in the form.

Heat release rate (HRR) is time-dependent and limited by fire load, compartment area or ventilation 
conditions (acc. to Thomas' equation) and fire service operations (empirical Pareto distribution or advanced
 "rescue" sub-model). The area of fire is also time-dependent and follows HRR function with regard to Heat
 Release Rate Per Unit Area (HRRPUA). Fuel to be burnt is chosen by user (fixed in all iterations), drawn from
 the set of default molecules or user-specified. Yields of fire effluents are linked to the molecule and also
 ventilation dependent.

Structural material properties are fixed in all iterations.

Openings' state is drawn from the Bernoulli distributions and depends on outdoor temperature for windows. Doors
are opened after 1st percentile of pre-evacuation time period, where others are constant throughout the
multisimulation iteration. Evacuation sub-model does not affect fire sub-model. Hence, it is possible (quite
 common in fact) that agents use the door from fire compartment but for fire model they are constantly closed.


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

Use [this aplet](https://homepage.divms.uiowa.edu/~mbognar/applets/lognormal.html) for assessing log-normal distributions parameters.

_Real numbers_ $\geq 0$ $[MJ/m^2]$


## Evacuation sub-model

### *Dispatch evacuee mode
Evacuees can be dispatched in three patterns: manual+probabilistic, probabilistic+manual, manual. 
* manual+probabilistic - evacuees inserted manually in Apainter are placed with highest priority, then
AAMKS randomly add others to achieve specified density.
* probabilistic+manual - similar to above but in the first place AAMKS randomly fill compartments with
agents and then add those placed by user.
* manual - only evacuees drawn by user will be added to the simulation.
_Default: manual+probabilistic_

### *Alarming time
Normal distribution. Should be set to zero when alarm is instantly announced in the whole area.

_Default:_ $\bar{t_a}=0$, $\sigma_{t_a}=0$.

### *Pre-evacuation time
Log-normal distribution of pre-evacuation time. Alternatively, 1st and 99th percentile can be specified. 

_Real numbers_ $[s]$_; default: depending on building type._

### *Pre-evacuation time in fire origin
Log-normal distribution of pre-evacuation time in the compartment of fire-origin. Alternatively, 1st and 99th percentile can be specified 

_Real numbers_ $[s]$_; default: (none, none, 10, 60)._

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


