# Traditional male circumcision for initial population in Migori

*Category: [Male circumcision](Model-Events-(campaign.json))*

Same mechanism for Migori (node 4): 41% traditional circumcision coverage of the initial male population.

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
                0.59,
                0.41
            ],
            "New_Property_Value": "InterventionStatus:None",
            "class": "HIVRandomChoice"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Traditional male circumcision for initial population in Migori",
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
