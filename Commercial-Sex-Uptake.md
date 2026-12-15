# Commercial Sex: Uptake

*Category: [Sex Work](Model-Events-(campaign.json))*

The previous event triggers this after the delay to actually initiate sex work: the agent's `Risk` property is set to `HIGH`, which raises partner formation rates, concurrency, and STI co-infection status.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "New_Property_Value": "",
                "Target_Property_Key": "Risk",
                "Target_Property_Value": "HIGH",
                "class": "PropertyValueChanger"
            },
            "Trigger_Condition_List": [
                "Commercial_Uptake"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Commercial Sex: Uptake",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1961,
    "class": "CampaignEventByYear"
}
```
