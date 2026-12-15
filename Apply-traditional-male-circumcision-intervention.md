# Apply traditional male circumcision intervention

*Category: [Male circumcision](Model-Events-(campaign.json))*

The executor of the circumcision decisions above: when an agent is chosen by `WillReceiveTraditionalMaleCircumcision` or `WillReceiveMedicalMaleCircumcision`, this event applies the actual `MaleCircumcision` intervention (broadcasting `Non_Program_MC`). Closes the MALE CIRCUMCISION block.

## Campaign JSON

```
{
    "END": "MALE CIRCUMCISION",
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Distributed_Event_Trigger": "Non_Program_MC",
                "class": "MaleCircumcision"
            },
            "Target_Demographic": "ExplicitGender",
            "Target_Gender": "Male",
            "Trigger_Condition_List": [
                "WillReceiveTraditionalMaleCircumcision",
                "WillReceiveMedicalMaleCircumcision"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Apply traditional male circumcision intervention",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1961,
    "class": "CampaignEventByYear"
}
```
