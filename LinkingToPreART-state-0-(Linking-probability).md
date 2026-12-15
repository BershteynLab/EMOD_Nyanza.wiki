# LinkingToPreART: state 0 (Linking probability)

*Category: [Pre-ART linking](Model-Events-(campaign.json))*

Whether an eligible-but-not-yet-treatment patient successfully links into pre-ART care: sigmoid in calendar year with Ramp_Min=0.466, Ramp_MidYear=2005.2, Ramp_Max=0.717 (these literal values are the calibrated `PreARTLink*` parameters injected via the campaign template). Success -> `OnPreART0`; failure -> lost-to-follow-up re-entry (`HCTUptakePostDebut9`).

## Campaign JSON

```
{
    "BEGIN": "PRE-ART LINKING",
    "END": "PRE-ART LINKING",
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever",
                    "InterventionStatus:OnART",
                    "InterventionStatus:LinkingToART",
                    "InterventionStatus:OnPreART"
                ],
                "Negative_Diagnosis_Event": "HCTUptakePostDebut9",
                "New_Property_Value": "InterventionStatus:LinkingToPreART",
                "Positive_Diagnosis_Event": "OnPreART0",
                "Ramp_Max": 0.7167256140410179,
                "Ramp_MidYear": 2005.2082141030846,
                "Ramp_Min": 0.46599551017497576,
                "class": "HIVSigmoidByYearAndSexDiagnostic"
            },
            "Actual_IndividualIntervention_Config__KP_PreART_Link": "<-- MARKER",
            "Trigger_Condition_List": [
                "LinkingToPreART0"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "LinkingToPreART: state 0 (Linking probability)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
