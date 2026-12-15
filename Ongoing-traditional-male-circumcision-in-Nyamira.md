# Ongoing traditional male circumcision in Nyamira

*Category: [Male circumcision](Model-Events-(campaign.json))*

Ongoing traditional circumcision for Nyamira births: 96.5%.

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
                    0.035,
                    0.965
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
    "Event_Name": "Ongoing traditional male circumcision in Nyamira",
    "Nodeset_Config": {
        "Node_List": [
            5
        ],
        "class": "NodeSetNodeList"
    },
    "Start_Year": 1975,
    "class": "CampaignEventByYear"
}
```
