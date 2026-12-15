# Commercial Sex (Male): Delay to Dropout

*Category: [Sex Work](Model-Events-(campaign.json))*

Male counterpart of the female delay-to-dropout: client 'career' length is uniform between 730 and 10950 days (2-30 years), then `Commercial_Dropout` is broadcast. #unsourced.

## Campaign JSON

```
{
    "END": "COMMERCIAL SEX",
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Broadcast_Event": "Commercial_Dropout",
                "Delay_Period_Distribution": "UNIFORM_DISTRIBUTION",
                "Delay_Period_Max": 10950,
                "Delay_Period_Min": 730,
                "Event_Or_Config": "Event",
                "New_Property_Value": "",
                "class": "HIVDelayedIntervention"
            },
            "Target_Demographic": "ExplicitGender",
            "Target_Gender": "Male",
            "Trigger_Condition_List": [
                "Commercial_Uptake"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Commercial Sex (Male): Delay to Dropout",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1961,
    "class": "CampaignEventByYear"
}
```
