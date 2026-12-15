# Commercial Sex (Male): Delay to Uptake

*Category: [Sex Work](Model-Events-(campaign.json))*

Male counterpart of the female delay-to-uptake: chosen males wait a uniform-random delay of up to 3650 days (10 years) after debut before broadcasting `Commercial_Uptake` (clients patronize sex work longer/later than FSWs enter it). #unsourced.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Broadcast_Event": "Commercial_Uptake",
                "Delay_Period_Distribution": "UNIFORM_DISTRIBUTION",
                "Delay_Period_Max": 3650,
                "Event_Or_Config": "Event",
                "New_Property_Value": "",
                "class": "HIVDelayedIntervention"
            },
            "Target_Demographic": "ExplicitGender",
            "Target_Gender": "Male",
            "Trigger_Condition_List": [
                "Commercial_DelayFromDebutToUptake"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Commercial Sex (Male): Delay to Uptake",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1961,
    "class": "CampaignEventByYear"
}
```
