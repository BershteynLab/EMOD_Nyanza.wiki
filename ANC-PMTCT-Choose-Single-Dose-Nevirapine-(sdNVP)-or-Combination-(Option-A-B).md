# ANC/PMTCT: Choose Single-Dose Nevirapine (sdNVP) or Combination (Option A/B)

*Category: [ANC and PMTCT](Model-Events-(campaign.json))*

Regime assignment for ANC-diagnosed women who are not entering staging: a sigmoid in calendar year (midpoint 2008.4) decides between the older, less effective single-dose nevirapine regimen (`Needs_sdNVP_PMTCT`) and combination prophylaxis (`Needs_Combination_PMTCT`), capturing Kenya's 2008-2010 switch in PMTCT guidelines.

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
                    "InterventionStatus:TestingOnSymptomatic"
                ],
                "Negative_Diagnosis_Event": "Needs_Combination_PMTCT",
                "New_Property_Value": "InterventionStatus:TestingOnANC",
                "Positive_Diagnosis_Event": "Needs_sdNVP_PMTCT",
                "Ramp_MidYear": 2008.4,
                "Ramp_Rate": -1,
                "class": "HIVSigmoidByYearAndSexDiagnostic"
            },
            "Trigger_Condition_List": [
                "HIV_Positive_at_ANC"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "ANC/PMTCT: Choose Single-Dose Nevirapine (sdNVP) or Combination (Option A/B)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
