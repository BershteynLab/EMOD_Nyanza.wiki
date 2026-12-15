# Consider immediate ART (after 2016?) - Male

*Category: [Care cascade policy (90-90-90 era)](Model-Events-(campaign.json))*

MALE counterpart of the treat-all event: newly diagnosed men at `ARTStaging9` go directly onto ART with probability ramping 0.8 -> 0.85 over 2016-2018 (slightly lower than women, reflecting worse male cascade engagement). Same calibration marker.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever",
                    "InterventionStatus:OnART"
                ],
                "Negative_Diagnosis_Event": "ARTStaging1",
                "New_Property_Value": "InterventionStatus:HCTTestingLoop",
                "Positive_Diagnosis_Event": "OnART1",
                "Time_Value_Map": {
                    "Times": [
                        1990,
                        2016,
                        2017,
                        2018
                    ],
                    "Values": [
                        0,
                        0.8,
                        0.825,
                        0.85
                    ],
                    "Values__KP__90_90_90_ENROLL_ART_HCT_TESTING_LOOP": "<==marker"
                },
                "class": "HIVPiecewiseByYearAndSexDiagnostic"
            },
            "New_Property_Value": "",
            "Target_Demographic": "ExplicitGender",
            "Target_Gender": "Male",
            "Trigger_Condition_List": [
                "ARTStaging9"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Consider immediate ART (after 2016?) - Male",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
