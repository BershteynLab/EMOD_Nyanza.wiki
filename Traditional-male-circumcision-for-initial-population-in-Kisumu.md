# Traditional male circumcision for initial population in Kisumu

*Category: [Male circumcision](Model-Events-(campaign.json))*

Same mechanism for Kisumu (node 3): 32.2% traditional circumcision coverage of the initial male population.

## Campaign JSON

```
{
    "BEGIN": "MALE CIRCUMCISION",
    "Event_Coordinator_Config": {
        "Intervention_Config": {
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
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Traditional male circumcision for initial population in Kisumu",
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
