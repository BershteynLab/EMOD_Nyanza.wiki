
```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Intervention_Config": {
                    "Broadcast_Event": "CheckIfNewIndexPartners",
                    "class": "BroadcastEvent"
                },
                "Maximum_Partners": 2,
                "Minimum_Duration_Years": 0.05,
                "New_Property_Value": "",
                "Prioritize_Partners_By": "LONGER_TIME_IN_RELATIONSHIP",
                "Relationship_Types": [],
                "class": "InterventionForCurrentPartners"
            },
            "Trigger_Condition_List": [
                "OnART1"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Flag new HIV-positive patients' partners",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
