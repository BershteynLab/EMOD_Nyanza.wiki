
```
{
    "BEGIN": "ART LINKING",
    "END": "ART LINKING",
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever",
                    "InterventionStatus:OnART"
                ],
                "Negative_Diagnosis_Event": "HCTUptakePostDebut3",
                "New_Property_Value": "InterventionStatus:LinkingToART",
                "Positive_Diagnosis_Event": "OnART0",
                "Ramp_Max": 0.9732844749292615,
                "Ramp_MidYear": 2000.4100862480045,
                "class": "HIVSigmoidByYearAndSexDiagnostic"
            },
            "Actual_IndividualIntervention_Config__KP_ART_Link": "<-- MARKER",
            "Trigger_Condition_List": [
                "LinkingToART0"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "LinkingToART: state 0 (Linking probability)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
