
```
{
    "Event_Name": "Mark partners of those in ANC",
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Intervention_List": [
                    {
                        "Broadcast_Event": "ANCPartners_Flag",
                        "New_Property_Value": "ANCPartners_Flag:Yes",
                        "class": "BroadcastEvent"
                    }
                ],
                "class": "MultiInterventionDistributor"
            },
            "Property_Restrictions_Within_Node": [
                {
                    "ANCPartners_Flag": "No"
                }
            ],
            "Trigger_Condition_List": [
                "CheckIfANCPartners"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
