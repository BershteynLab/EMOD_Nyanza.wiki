# [HIGH + MEDIUM risk]: STI co-infection at debut

*Category: [STI co-infection](Model-Events-(campaign.json))*

For agents reaching sexual debut during the simulation (`STIDebut`): HIGH/MEDIUM-risk agents are co-infected with probability 30%, keeping STI prevalence in the newly-debuting cohort consistent with the initial-population events above.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "New_STI_CoInfection_Status": 1,
                "class": "ModifyStiCoInfectionStatus"
            },
            "Demographic_Coverage": 0.3,
            "Demographic_Coverage__KP_STI_Coinfection_HIGH_MEDIUM_Risk": "<-- MARKER",
            "Property_Restrictions_Within_Node": [
                {
                    "Risk": "HIGH"
                },
                {
                    "Risk": "MEDIUM"
                }
            ],
            "Target_Demographic": "ExplicitGender",
            "Trigger_Condition_List": [
                "STIDebut"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "[HIGH + MEDIUM risk]: STI co-infection at debut",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "class": "CampaignEvent"
}
```
