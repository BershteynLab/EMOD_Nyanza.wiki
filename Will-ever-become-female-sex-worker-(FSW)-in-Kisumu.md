# Will ever become female sex worker (FSW) in Kisumu

*Category: [Sex Work](Model-Events-(campaign.json))*

The following events set the FSW population in Kisumu. Same mechanism, node 3, lifetime probability 0.14982.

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
                        0.14982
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
    "Event_Name": "Will ever become female sex worker (FSW) in Kisumu",
    "Nodeset_Config": {
        "Node_List": [
            3
        ],
        "class": "NodeSetNodeList"
    },
    "class": "CampaignEvent"
}
```
