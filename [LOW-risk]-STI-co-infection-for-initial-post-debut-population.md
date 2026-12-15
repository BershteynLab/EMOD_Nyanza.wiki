# [LOW risk]: STI co-infection for initial post-debut population

*Category: [STI co-infection](Model-Events-(campaign.json))*

Same as the HIGH/MEDIUM event but for the LOW-risk initial population: 10% co-infected at start. Templated by `Demographic_Coverage__KP_STI_Coinfection_LOW_Risk`.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Demographic_Coverage": 0.1,
        "Demographic_Coverage__KP_STI_Coinfection_LOW_Risk": "<-- MARKER",
        "Intervention_Config": {
            "Positive_Diagnosis_Config": {
                "New_STI_CoInfection_Status": 1,
                "class": "ModifyStiCoInfectionStatus"
            },
            "class": "STIIsPostDebut"
        },
        "Property_Restrictions": [
            "Risk:LOW"
        ],
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "[LOW risk]: STI co-infection for initial post-debut population",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "class": "CampaignEvent"
}
```
