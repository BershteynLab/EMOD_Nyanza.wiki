# Commercial Sex (Male): FSW client in Homa Bay: at sexual debut, decide if will ever become an FSW client in his lifetime

*Category: [Sex Work](Model-Events-(campaign.json))*

The following events set the FSW client population in Homa Bay. As of 2023-08-16, there is no documented source for the FSW client population size #unsourced. At sexual debut, each male agent in node 1 draws a lifetime decision: with probability 0.063 he enters the male commercial-sex pathway (`Commercial_DelayFromDebutToUptake`).

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Event_Or_Config ": "Event",
                "Interpolation_Order": 1,
                "New_Property_Value": "",
                "Positive_Diagnosis_Event": "Commercial_DelayFromDebutToUptake",
                "Time_Value_Map": {
                    "Times": [
                        1961
                    ],
                    "Values": [
                        0.063
                    ]
                },
                "class": "HIVPiecewiseByYearAndSexDiagnostic"
            },
            "Target_Demographic": "ExplicitGender",
            "Target_Gender": "Male",
            "Trigger_Condition_List": [
                "STIDebut"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Commercial Sex (Male): FSW client in Homa Bay: at sexual debut, decide if will ever become an FSW client in his lifetime",
    "Nodeset_Config": {
        "Node_List": [
            1
        ],
        "class": "NodeSetNodeList"
    },
    "Start_Year": 1961,
    "class": "CampaignEventByYear"
}
```
