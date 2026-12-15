# LostForever: state 0

*Category: [Lost forever](Model-Events-(campaign.json))*

Terminal care state: sets `InterventionStatus:LostForever` and broadcasts `LTFU0`. Almost every cascade intervention lists `LostForever` as a disqualifying property, so these agents exit the care cascade for good (but remain infectious).

## Campaign JSON

```
{
    "BEGIN": "LOST FOREVER",
    "END": "LOST FOREVER",
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Broadcast_Event": "LTFU0",
                "New_Property_Value": "InterventionStatus:LostForever",
                "class": "BroadcastEvent"
            },
            "Trigger_Condition_List": [
                "LostForever0"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "LostForever: state 0",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
