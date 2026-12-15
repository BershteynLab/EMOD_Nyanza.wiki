# ANC/PMTCT: Diagnostic Test (HIV rapid diagnostic)

*Category: [ANC and PMTCT](Model-Events-(campaign.json))*

The rapid diagnostic test performed at ANC for women who accepted testing. Positive -> `HIV_Positive_at_ANC` (which also sets `Known_Positive` via the tracker event); negative -> she returns to the normal testing loops.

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
                    "InterventionStatus:ARTStaging",
                    "InterventionStatus:TestingOnSymptomatic"
                ],
                "Event_Or_Config": "Event",
                "New_Property_Value": "InterventionStatus:TestingOnANC",
                "Positive_Diagnosis_Event": "HIV_Positive_at_ANC",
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
                "Needs_PMTCT_Diagnostic_Test"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "ANC/PMTCT: Diagnostic Test (HIV rapid diagnostic)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
