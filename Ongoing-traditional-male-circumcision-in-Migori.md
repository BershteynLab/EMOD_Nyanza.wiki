# Ongoing traditional male circumcision in Migori

*Category: [Male circumcision](Model-Events-(campaign.json))*

Ongoing traditional circumcision for Migori births: 41%.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Choice_Names": [
                    "WillNotReceiveTraditionalMaleCircumcision",
                    "WillReceiveTraditionalMaleCircumcision"
                ],
                "Choice_Probabilities": [
                    0.59,
                    0.41
                ],
                "New_Property_Value": "InterventionStatus:None",
                "class": "HIVRandomChoice"
            },
            "Trigger_Condition_List": [
                "Births"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Ongoing traditional male circumcision in Migori",
    "Nodeset_Config": {
        "Node_List": [
            4
        ],
        "class": "NodeSetNodeList"
    },
    "Start_Year": 1975,
    "class": "CampaignEventByYear"
}
```
