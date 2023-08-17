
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
                        2009,
                        2010,
                        2011,
                        2012,
                        2017,
                        2019
                    ],
                    "Values": [
                        0,
                        0.7,
                        0.8,
                        0.8,
                        0.8,
                        0.85,
                        0.9
                    ],
                    "Values__KP__90_90_90_ENROLL_ART_HCT_UPTAKE_POST_DEBUT": "<==marker"
                },
                "class": "HIVPiecewiseByYearAndSexDiagnostic"
            },
            "New_Property_Value": "",
            "Target_Demographic": "ExplicitGender",
            "Target_Gender": "Female",
            "Trigger_Condition_List": [
                "HCTUptakePostDebut7"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Consider increased testing uptake (after 2009?)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
