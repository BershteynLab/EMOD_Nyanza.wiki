# Mark those at the facility

*Category: [Individual Property Trackers](Model-Events-(campaign.json))*

Marks every agent who shows up for a test (`HCTTestingLoop1`) with `Facility_Flag:Yes` (if not already flagged), identifying the population physically present at a health facility for facility-based intervention analyzers.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Broadcast_Event": "Facility_Flag",
                "New_Property_Value": "Facility_Flag:Yes",
                "class": "BroadcastEvent"
            },
            "Property_Restrictions_Within_Node": [
                {
                    "Facility_Flag": "No"
                }
            ],
            "Trigger_Condition_List": [
                "HCTTestingLoop1"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Mark those at the facility",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
