# ART Staging: state 0 (HIV rapid diagnostic)

*Category: [ART staging](Model-Events-(campaign.json))*

The confirmatory rapid diagnostic at the head of the ART cascade, reached from symptomatic presentation, EID, or the treat-all pathway. Positive -> `ARTStaging1` (also sets `Known_Positive`); negative -> back to the testing loops.

## Campaign JSON

```
{
    "BEGIN": "ART STAGING",
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Base_Specificity": 1,
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever",
                    "InterventionStatus:OnART",
                    "InterventionStatus:LinkingToART",
                    "InterventionStatus:OnPreART",
                    "InterventionStatus:LinkingToPreART"
                ],
                "Event_Or_Config": "Event",
                "New_Property_Value": "InterventionStatus:ARTStagingDiagnosticTest",
                "Positive_Diagnosis_Event": "ARTStaging1",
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
                "ARTStaging0"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "ART Staging: state 0 (HIV rapid diagnostic)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
