# Commercial Sex (Male): FSW client in Nyamira: at sexual debut, decide if will ever become an FSW client in his lifetime

*Category: [Sex Work](Model-Events-(campaign.json))*

The following events set the FSW client population in Nyamira. #unsourced. Same mechanism, node 5, lifetime probability 0.0811.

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
                        0.0811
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
    "Event_Name": "Commercial Sex (Male): FSW client in Nyamira: at sexual debut, decide if will ever become an FSW client in his lifetime",
    "Nodeset_Config": {
        "Node_List": [
            5
        ],
        "class": "NodeSetNodeList"
    },
    "Start_Year": 1961,
    "class": "CampaignEventByYear"
}
```
