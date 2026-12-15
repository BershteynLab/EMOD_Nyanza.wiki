# Traditional male circumcision for initial population in Kisii

*Category: [Male circumcision](Model-Events-(campaign.json))*

Same mechanism for Kisii (node 2): 94.8% traditional circumcision coverage of the initial male population (Kisii has near-universal traditional circumcision, unlike the lakeside counties).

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
                0.052,
                0.948
            ],
            "New_Property_Value": "InterventionStatus:None",
            "class": "HIVRandomChoice"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Traditional male circumcision for initial population in Kisii",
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
