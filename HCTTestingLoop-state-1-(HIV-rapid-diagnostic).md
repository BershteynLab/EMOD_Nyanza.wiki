# HCTTestingLoop: state 1 (HIV rapid diagnostic)

*Category: [HCT testing loop](Model-Events-(campaign.json))*

The test itself: an `HIVRapidHIVDiagnostic` with sensitivity varying versus time since infection and base specificity from the test configuration. Positive -> `ARTStaging9` (where the treat-all events may route directly to ART); negative -> back to the loop delay (`HCTTestingLoop0`).

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Base_Specificity": 1,
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever",
                    "InterventionStatus:OnART",
                    "InterventionStatus:LinkingToART",
                    "InterventionStatus:OnPreART",
                    "InterventionStatus:LinkingToPreART",
                    "InterventionStatus:ARTStaging"
                ],
                "Event_Or_Config": "Event",
                "Negative_Diagnosis_Event": "HCTTestingLoop0",
                "New_Property_Value": "InterventionStatus:HCTTestingLoop",
                "Positive_Diagnosis_Event": "ARTStaging9",
                "Sensitivity_Type": "VERSUS_TIME",
                "Sensitivity_Versus_Time": {
                    "Times": [
                        0,
                        29,
                        30,
                        60,
                        90
                    ],
                    "Values": [
                        0,
                        0,
                        0.3,
                        0.7,
                        0.95
                    ]
                },
                "class": "HIVRapidHIVDiagnostic"
            },
            "Trigger_Condition_List": [
                "HCTTestingLoop1"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "HCTTestingLoop: state 1 (HIV rapid diagnostic)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
