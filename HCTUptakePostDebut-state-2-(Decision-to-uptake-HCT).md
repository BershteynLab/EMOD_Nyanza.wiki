# HCTUptakePostDebut: state 2 (Decision to uptake HCT)

*Category: [HCT uptake after debut](Model-Events-(campaign.json))*

The recurring testing decision for sexually active, accessibility-gated agents: sigmoid in calendar year (Ramp_Min=-0.01, Ramp_MidYear=2006, Ramp_Max=0.15, by sex). Positive -> enters the HCT testing loop; negative -> `HCTUptakePostDebut7`, where the 'Consider increased testing uptake' events may intervene before the loop restarts. The inner intervention is templated by `Actual_IndividualIntervention_Config__KP_HCTUptakePostDebut`.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                ".Ramp_Max": 0.0,
                "Default_Value": 0,
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever",
                    "InterventionStatus:OnART",
                    "InterventionStatus:LinkingToART",
                    "InterventionStatus:OnPreART",
                    "InterventionStatus:LinkingToPreART",
                    "InterventionStatus:ARTStaging",
                    "InterventionStatus:HCTTestingLoop"
                ],
                "Negative_Diagnosis_Event": "HCTUptakePostDebut7",
                "New_Property_Value": "InterventionStatus:HCTUptakePostDebut",
                "Positive_Diagnosis_Event": "HCTTestingLoop1",
                "Ramp_Max": 0.15,
                "Ramp_MidYear": 2006,
                "Ramp_Min": -0.01,
                "class": "HIVSigmoidByYearAndSexDiagnostic"
            },
            "Actual_IndividualIntervention_Config__KP_HCTUptakePostDebut": "<-- MARKER",
            "Property_Restrictions_Within_Node": [
                {
                    "Accessibility": "Yes"
                }
            ],
            "Trigger_Condition_List": [
                "HCTUptakePostDebut2"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "HCTUptakePostDebut: state 2 (Decision to uptake HCT)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
