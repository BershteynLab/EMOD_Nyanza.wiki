
```
{
    "BEGIN": "HCT UPTAKE AT DEBUT",
    "END": "HCT UPTAKE AT DEBUT",
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever",
                    "InterventionStatus:OnART",
                    "InterventionStatus:LinkingToART",
                    "InterventionStatus:OnPreART",
                    "InterventionStatus:LinkingToPreART",
                    "InterventionStatus:ARTStaging"
                ],
                "Negative_Diagnosis_Event": "HCTUptakePostDebut1",
                "New_Property_Value": "InterventionStatus:HCTUptakeAtDebut",
                "Positive_Diagnosis_Event": "HCTTestingLoop1",
                "Ramp_Max": 0.05,
                "Ramp_MidYear": 2005,
                "Ramp_Min": -0.005,
                "class": "HIVSigmoidByYearAndSexDiagnostic"
            },
            "Property_Restrictions_Within_Node": [
                {
                    "Accessibility": "Yes"
                }
            ],
            "Trigger_Condition_List": [
                "STIDebut"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "HCTUptakeAtDebut: state 0 (decision, sigmoid by year and sex)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
