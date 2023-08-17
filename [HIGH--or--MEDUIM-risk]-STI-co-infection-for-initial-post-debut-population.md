
```
{
    "BEGIN": "STI CO-INFECTION",
    "Event_Coordinator_Config": {
        "Demographic_Coverage": 0.3,
        "Demographic_Coverage__KP_STI_Coinfection_HIGH_MEDIUM_Risk": "<-- MARKER",
        "Intervention_Config": {
            "Positive_Diagnosis_Config": {
                "New_STI_CoInfection_Status": 1,
                "class": "ModifyStiCoInfectionStatus"
            },
            "class": "STIIsPostDebut"
        },
        "Property_Restrictions_Within_Node": [
            {
                "Risk": "HIGH"
            },
            {
                "Risk": "MEDIUM"
            }
        ],
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "[HIGH + MEDUIM risk]: STI co-infection for initial post-debut population",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "class": "CampaignEvent"
}
```
