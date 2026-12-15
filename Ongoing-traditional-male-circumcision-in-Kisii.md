# Ongoing traditional male circumcision in Kisii

*Category: [Male circumcision](Model-Events-(campaign.json))*

Ongoing traditional circumcision for Kisii births: 94.8%.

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
                    0.052,
                    0.948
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
    "Event_Name": "Ongoing traditional male circumcision in Kisii",
    "Nodeset_Config": {
        "Node_List": [
            2
        ],
        "class": "NodeSetNodeList"
    },
    "Start_Year": 1975,
    "class": "CampaignEventByYear"
}
```
