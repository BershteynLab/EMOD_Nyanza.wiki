
```
{
    "Event_Name": "Increase care accessibility",
    "COMMENT": "Assume people without the intervention are Accessibility:No - people not set to Yes when born - the other 20%.",
    "Event_Coordinator_Config": {
        "End_Year": 2099,
        "Intervention_Config": {
            "Broadcast_Event": "ShouldNotHappen",
            "Delay_Period_Constant": 1000000,
            "Delay_Period_Distribution": "CONSTANT_DISTRIBUTION",
            "Intervention_Name": "Accessibility_Delay",
            "New_Property_Value": "Accessibility:Yes",
            "class": "HIVDelayedIntervention"
        },
        "Time_Value_Map": {
            "Times": [
                2010,
                2011,
                2012
            ],
            "Values": [
                0.8,
                0.9,
                1.0
            ]
        },
        "Update_Period": 30.4166667,
        "class": "ReferenceTrackingEventCoordinatorHIV"
    },
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 2010,
    "class": "CampaignEventByYear"
}
```
