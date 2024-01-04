**WIKI PAGES ARE CURRENTLY UNDER DEVELOPMENT**


# What AAMKS is?
AAMKS is a stochastic framework for fire risk assessment support. It provides quantified assessment regarding human safety in fire with so called multisimulations. Core of the multisimulation process is parallel Monte Carlo simulating of fire and evacuation.

It is aimed to support fire experts and engineers in risk-aware decision making based rather on quantified data than on intuition. We want to provide an easy-to-use and open-source tool that can be used fr that purpose.

<!--Structural chart of AAMKS:

<img src="https://github.com/aamks/aamks/assets/27781986/497ee4ef-3de6-476f-9ca5-87eaa3e0ada4" alt="drawing" width="500"/>
-->


# What AAMKS is not?
AAMKS is **not an oracle**, obviously. Although on its basis there are powerful and widely recognized deterministic models, one should always be aware of what is going on inside AAMKS. Any expertise or judgment supported by this framework should be made by trained and professional users who went thoroughly through AAMKS workflow and details.

In order to provide enough data for valid Monte Carlo assessment with reasonable computational effort AAMKS, like every other model, **is based on simplification and assumptions**. Most of them are described in details on this wiki pages or in referenced literature.

# Capabilities
Using this framework user can assess individual and societal risk of incapacitation in building fire. It can also provide some statistical insight in fire environment modeled in the building on wide spectra of possible scenarios.

# Limitations
## Fire sub-model
We use CFAST as the fire sub-model. Refer to their User's and Technical Reference Guides for more information on it and its limitations - https://pages.nist.gov/cfast/manuals.html.

## Evacuation sub-model
RVO2 and pynavmesh technologies are used to model evacuation process. No social behaviors are implemented at the moment. Current model is a simple hydraulic model with advanced collision-avoidance capabilities. AAMKS support movement on a plane and allows connections between two planes. That mechanism can be used for modeling mulltistorey objects and stairwells.

## Uncertainties
Like every other modeling process fire risk assessment with AAMKS is burdened with some uncertainties. Usually user is not able to eliminate them, however being aware of the sources one can limit them and include in conclusions and judgments based on the results.

# Resources
## Books
Adam Krasuski, _Multisimulation: stochastic simulations for the assessment of building fire safety_, Repozytorium Cyfrowe APoż, accessed September 1, 2023, https://bibliotekasgsp.locloud.pl/items/show/120.

## Journal articles
Krasuski A. et al., _Risk-aware decision maiking in safety investments---Applcation of stochastic simulations and judgment value method_, Fire Safety Journal, 2022 (https://doi.org/10.1016/j.firesaf.2021.103491)

Krasuski A. and Kreński K., _A-Evac: The Evacuation Simulator for Stochastic Environment_, Fire Technology, 2019 (https://doi.org/10.1007/s10694-019-00827-7)
## Video tutorials
Visit [our YouTube channel](https://www.youtube.com/@aamks8947/playlists) to find out more. 

*Keep in mind that most of the videos were made for previous version of AAMKS. Nevertheless, most of them are still relevant.*
