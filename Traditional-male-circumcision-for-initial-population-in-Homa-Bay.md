# Traditional male circumcision for initial population in Homa Bay

*Category: [Male circumcision](Model-Events-(campaign.json))*

At the simulation start (1975, before the VMMC program), circumcises 24.9% of the initial male population in Homa Bay (node 1) via a lifetime random choice (`WillReceiveTraditionalMaleCircumcision`). Traditional circumcision is modeled as less effective than medical circumcision.

## Campaign JSON

```
{
    "BEGIN": "MALE CIRCUMCISION PRE-DATING VMMC PROGRAM",
    "Event_Coordinator_Config": {
        "Intervention_Config": {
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
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Traditional male circumcision for initial population in Homa Bay",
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
