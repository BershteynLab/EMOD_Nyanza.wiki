# Commercial Sex (Female): Delay to Dropout

*Category: [Sex Work](Model-Events-(campaign.json))*

This event sets the duration for which an agent will practice sex work. This duration is #unsourced. Drawn from a Weibull distribution; when the delay expires the event broadcasts `Commercial_Dropout`.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Broadcast_Event": "Commercial_Dropout",
                "Delay_Period_Distribution": "WEIBULL_DISTRIBUTION",
                "Delay_Period_Kappa": 3.312,
                "Delay_Period_Lambda": 2215,
                "Event_Or_Config": "Event",
                "New_Property_Value": "",
                "class": "HIVDelayedIntervention"
            },
            "Target_Demographic": "ExplicitGender",
            "Target_Gender": "Female",
            "Trigger_Condition_List": [
                "Commercial_Uptake"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Commercial Sex (Female): Delay to Dropout",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1961,
    "class": "CampaignEventByYear"
}
```
