# Consider increased testing uptake (after 2006?)

*Category: [Care cascade policy (90-90-90 era)](Model-Events-(campaign.json))*

MALE counterpart of 'Consider increased testing uptake (after 2009?)'. Men exiting the post-debut uptake loop (`HCTUptakePostDebut7`) are pushed into the HCT testing loop with probability 0 from 2007 onward at 0.5. The earlier start and lower ceiling reflect earlier male-testing campaigns. Same calibration marker as the female arm.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever",
                    "InterventionStatus:OnART",
                    "InterventionStatus:LinkingToART",
                    "InterventionStatus:OnPreART",
                    "InterventionStatus:LinkingToPreART",
                    "InterventionStatus:ARTStaging",
                    "InterventionStatus:HCTTestingLoop"
                ],
                "Negative_Diagnosis_Event": "HCTUptakePostDebut1",
                "New_Property_Value": "InterventionStatus:HCTUptakePostDebut",
                "Positive_Diagnosis_Event": "HCTTestingLoop1",
                "Time_Value_Map": {
                    "Times": [
                        1990,
                        2007,
                        2008,
                        2009,
                        2010,
                        2011,
                        2012
                    ],
                    "Values": [
                        0,
                        0.5,
                        0.5,
                        0.5,
                        0.5,
                        0.5,
                        0.5
                    ],
                    "Values__KP__90_90_90_ENROLL_ART_HCT_UPTAKE_POST_DEBUT": "<==marker"
                },
                "class": "HIVPiecewiseByYearAndSexDiagnostic"
            },
            "New_Property_Value": "",
            "Target_Demographic": "ExplicitGender",
            "Target_Gender": "Male",
            "Trigger_Condition_List": [
                "HCTUptakePostDebut7"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Consider increased testing uptake (after 2006?)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
