# Commercial Sex (Female): Delay to Uptake

*Category: [Sex Work](Model-Events-(campaign.json))*

This event sets the delay from sexual debut to beginning sex work. This delay period is #unsourced. Females chosen by the 'Will ever become FSW' events wait a uniform-random delay of up to 1825 days (5 years) after debut before broadcasting `Commercial_Uptake`.

## Campaign JSON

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
