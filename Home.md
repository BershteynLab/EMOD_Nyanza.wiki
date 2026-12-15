Welcome to the EMOD_Nyanza wiki!

## Model background

This project runs the **EMOD-HIV** model — an individual-based, stochastic simulation of sexual and vertical HIV transmission — calibrated to Kenya's former Nyanza Province (6 counties: Homa Bay, Kisii, Kisumu, Migori, Nyamira, Siaya). Agents ("Persons") age, form and dissolve sexual partnerships of three types (**transitory**, **informal**, **marital**) through a queue-based pair formation algorithm, and transmit HIV act-by-act with probabilities set by disease stage, co-infections, condom use, and interventions such as ART, PMTCT, and male circumcision. The epidemic is seeded in 1978 and simulated to the present under historically staged care-cascade (90-90-90) policies.

The full model methodology is described in Bershteyn, Klein, Wenger & Eckhoff, *Description of the EMOD-HIV Model v0.7*, [arXiv:1206.3720](https://arxiv.org/abs/1206.3720). Figures below are from that paper.

The architecture cleanly separates the contact-network module from within-host HIV biology, both built on a generic `Person` object; interventions (condoms, testing, ART) modify factors in either module.

![EMOD-HIV architecture](https://github.com/BershteynLab/EMOD_Nyanza/blob/main/.wiki/images/emod-hiv-architecture.png)

The three relationship types differ in their matrix of partnership age distributions (MOPAD), age gaps, and Weibull-distributed durations — transitory partnerships recruit the youngest individuals with the shortest durations; marital the oldest, with the largest age gaps and longest durations.

![Relationship types: MOPAD and durations](https://github.com/BershteynLab/EMOD_Nyanza/blob/main/.wiki/images/relationship-types-mopad.png)

Partnership formation uses the pair formation algorithm (PFA): males queue in a single line, females in age-bin queues; during processing each male samples a partner age bin from his MOPAD-derived conditional distribution.

![Pair formation algorithm](https://github.com/BershteynLab/EMOD_Nyanza/blob/main/.wiki/images/pair-formation-algorithm.png)

## Pages

* [Model Events](Model-Events-(campaign.json))

* [Demographic Data](DemographicData)

* [Calibration](Calibration)