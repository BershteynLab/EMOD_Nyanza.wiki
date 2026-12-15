# Will ever become female sex worker (FSW) in Homa Bay

*Category: [Sex Work](Model-Events-(campaign.json))*

The following events set the FSW population in Homa Bay. At sexual debut (`STIDebut`), each female agent in node 1 (Homa Bay) draws a lifetime decision: with probability 0.04034 she is routed into the commercial-sex pathway (`Commercial_DelayFromDebutToUptake`); otherwise nothing happens. One event per county, with county-specific lifetime probabilities.

## Campaign JSON

```
{
    "BEGIN": "COMMERCIAL SEX",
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
                        0.04034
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
    "Event_Name": "Will ever become female sex worker (FSW) in Homa Bay",
    "Nodeset_Config": {
        "Node_List": [
            1
        ],
        "class": "NodeSetNodeList"
    },
    "class": "CampaignEvent"
}
```
