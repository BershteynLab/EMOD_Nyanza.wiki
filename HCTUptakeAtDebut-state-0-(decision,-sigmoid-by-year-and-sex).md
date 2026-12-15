# HCTUptakeAtDebut: state 0 (decision, sigmoid by year and sex)

*Category: [HCT uptake at debut](Model-Events-(campaign.json))*

At sexual debut (`STIDebut`), accessibility-gated (`Accessibility:Yes`) agents decide whether to test immediately. The probability follows a sigmoid in calendar year (Ramp_Min=-0.005, Ramp_MidYear=2005, Ramp_Max=0.05, differentiated by sex): essentially nobody tests at debut in the 1990s, rising to ~5% by the mid-2000s. Positive -> straight into the testing loop (`HCTTestingLoop1`); negative -> the post-debut re-decision loop (`HCTUptakePostDebut1`).

## Campaign JSON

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
