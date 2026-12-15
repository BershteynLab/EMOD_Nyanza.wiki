# Commercial Sex: Dropout

*Category: [Sex Work](Model-Events-(campaign.json))*

The previous event triggers this after the delay to actually end sex work: the agent's `Risk` property is downgraded from `HIGH` to `MEDIUM` (not `LOW`, since sex-work history keeps risk elevated).

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "New_Property_Value": "",
                "Target_Property_Key": "Risk",
                "Target_Property_Value": "MEDIUM",
                "class": "PropertyValueChanger"
            },
            "Trigger_Condition_List": [
                "Commercial_Dropout"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Commercial Sex: Dropout",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1961,
    "class": "CampaignEventByYear"
}
```
