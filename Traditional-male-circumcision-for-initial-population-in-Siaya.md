# Traditional male circumcision for initial population in Siaya

*Category: [Male circumcision](Model-Events-(campaign.json))*

Same mechanism for Siaya (node 6): 25.2% traditional circumcision coverage of the initial male population.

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
                0.748,
                0.252
            ],
            "New_Property_Value": "InterventionStatus:None",
            "class": "HIVRandomChoice"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Traditional male circumcision for initial population in Siaya",
    "Nodeset_Config": {
        "Node_List": [
            6
        ],
        "class": "NodeSetNodeList"
    },
    "Start_Year": 1975,
    "class": "CampaignEventByYear"
}
```
