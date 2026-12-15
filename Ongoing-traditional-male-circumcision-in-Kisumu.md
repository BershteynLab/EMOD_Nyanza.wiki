# Ongoing traditional male circumcision in Kisumu

*Category: [Male circumcision](Model-Events-(campaign.json))*

Ongoing traditional circumcision for Kisumu births: 32.2%.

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
                    0.678,
                    0.322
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
    "Event_Name": "Ongoing traditional male circumcision in Kisumu",
    "Nodeset_Config": {
        "Node_List": [
            3
        ],
        "class": "NodeSetNodeList"
    },
    "Start_Year": 1975,
    "class": "CampaignEventByYear"
}
```
