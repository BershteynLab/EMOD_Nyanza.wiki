# Will ever become female sex worker (FSW) in Kisii

*Category: [Sex Work](Model-Events-(campaign.json))*

The following events set the FSW population in Kisii. Same mechanism as the Homa Bay event, node 2, lifetime probability 0.1302.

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
                        0.1302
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
    "Event_Name": "Will ever become female sex worker (FSW) in Kisii",
    "Nodeset_Config": {
        "Node_List": [
            2
        ],
        "class": "NodeSetNodeList"
    },
    "class": "CampaignEvent"
}
```
