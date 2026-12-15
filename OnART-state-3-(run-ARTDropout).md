# OnART: state 3 (run ARTDropout)

*Category: [ART](Model-Events-(campaign.json))*

Executes the dropout: the `ARTDropout` intervention stops treatment, so viral load rebounds toward setpoint.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "class": "ARTDropout"
            },
            "Trigger_Condition_List": [
                "OnART3"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "OnART: state 3 (run ARTDropout)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
