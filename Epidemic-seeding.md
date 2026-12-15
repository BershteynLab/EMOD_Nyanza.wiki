# Epidemic seeding

*Category: [Epidemic seeding](Model-Events-(campaign.json))*

Seeds the epidemic in 1978.38 by infecting 7.5% of HIGH-risk agents (`OutbreakIndividual`, `PrevalenceIncrease`). Both the seeding year (`Start_Year__KP_Seeding_Year`) and coverage (`Demographic_Coverage__KP_Seeding`) are calibration markers, so OptimTool can tune the epidemic's starting size and date.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Demographic_Coverage": 0.075,
        "Demographic_Coverage__KP_Seeding": "<-- MARKER",
        "Intervention_Config": {
            "Event_Name": "Outbreak (not used)",
            "Incubation_Period_Override": 0,
            "Outbreak_Source": "PrevalenceIncrease",
            "class": "OutbreakIndividual"
        },
        "Property_Restrictions": [
            "Risk:HIGH"
        ],
        "Travel_Linked": 0,
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Epidemic seeding",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1978.3813879660481,
    "Start_Year__KP_Seeding_Year": "<-- MARKER",
    "class": "CampaignEventByYear"
}
```
