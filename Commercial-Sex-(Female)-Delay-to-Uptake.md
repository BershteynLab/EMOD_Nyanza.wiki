This events sets the delay from sexual debut to beginning sex work. This delay period is #unsourced.

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Broadcast_Event": "Commercial_Uptake",
                "Delay_Period_Distribution": "UNIFORM_DISTRIBUTION",
                "Delay_Period_Max": 1825,
                "Event_Or_Config": "Event",
                "New_Property_Value": "",
                "class": "HIVDelayedIntervention"
            },
            "Target_Demographic": "ExplicitGender",
            "Target_Gender": "Female",
            "Trigger_Condition_List": [
                "Commercial_DelayFromDebutToUptake"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Commercial Sex (Female): Delay to Uptake",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1961,
    "class": "CampaignEventByYear"
}
```
