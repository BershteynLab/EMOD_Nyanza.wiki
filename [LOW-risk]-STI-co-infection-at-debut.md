
```
{
    "END": "STI CO-INFECTION",
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "New_STI_CoInfection_Status": 1,
                "class": "ModifyStiCoInfectionStatus"
            },
            "Demographic_Coverage": 0.1,
            "Demographic_Coverage__KP_STI_Coinfection_LOW_Risk": "<-- MARKER",
            "Property_Restrictions": [
                "Risk:LOW"
            ],
            "Target_Demographic": "ExplicitGender",
            "Trigger_Condition_List": [
                "STIDebut"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "[LOW risk]: STI co-infection at debut",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "class": "CampaignEvent"
}
```
