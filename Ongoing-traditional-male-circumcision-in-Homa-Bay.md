# Ongoing traditional male circumcision in Homa Bay

*Category: [Male circumcision](Model-Events-(campaign.json))*

Applies the same county-specific traditional-circumcision probability (24.9% in Homa Bay) to every male agent as it is born (`Births` trigger), so the practice continues at constant prevalence throughout the simulation.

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
                    0.751,
                    0.249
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
    "Event_Name": "Ongoing traditional male circumcision in Homa Bay",
    "Nodeset_Config": {
        "Node_List": [
            1
        ],
        "class": "NodeSetNodeList"
    },
    "Start_Year": 1975,
    "class": "CampaignEventByYear"
}
```
