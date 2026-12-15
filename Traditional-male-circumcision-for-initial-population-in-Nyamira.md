# Traditional male circumcision for initial population in Nyamira

*Category: [Male circumcision](Model-Events-(campaign.json))*

Same mechanism for Nyamira (node 5): 96.5% traditional circumcision coverage of the initial male population.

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
                0.035,
                0.965
            ],
            "New_Property_Value": "InterventionStatus:None",
            "class": "HIVRandomChoice"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Traditional male circumcision for initial population in Nyamira",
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
