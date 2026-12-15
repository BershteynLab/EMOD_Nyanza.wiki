# Will ever become female sex worker (FSW) in Nyamira

*Category: [Sex Work](Model-Events-(campaign.json))*

The following events set the FSW population in Nyamira. Same mechanism, node 5, lifetime probability 0.05192.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Interpolation_Order": 1,
                "New_Property_Value": "",
                "Positive_Diagnosis_Event": "Commercial_DelayFromDebutToUptake",
                "Time_Value_Map": {
                    "Times": [
                        1960
                    ],
                    "Values": [
                        0.05192
                    ]
                },
                "class": "HIVPiecewiseByYearAndSexDiagnostic"
            },
            "Target_Demographic": "ExplicitGender",
            "Target_Gender": "Female",
            "Trigger_Condition_List": [
                "STIDebut"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Will ever become female sex worker (FSW) in Nyamira",
    "Nodeset_Config": {
        "Node_List": [
            5
        ],
        "class": "NodeSetNodeList"
    },
    "class": "CampaignEvent"
}
```
