# ANC/PMTCT: Combination Option A or B?

*Category: [ANC and PMTCT](Model-Events-(campaign.json))*

Among women receiving combination prophylaxis, chooses Option A (`Needs_Option_A`) vs Option B (`Needs_Option_B`). The time-value map switches to 100% Option B from 2013.249, when Kenya adopted Option B nationally.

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
                "Negative_Diagnosis_Event": "Needs_Option_A",
                "New_Property_Value": "InterventionStatus:TestingOnANC",
                "Positive_Diagnosis_Event": "Needs_Option_B",
                "Time_Value_Map": {
                    "Times": [
                        2013.249
                    ],
                    "Values": [
                        1
                    ]
                },
                "class": "HIVPiecewiseByYearAndSexDiagnostic"
            },
            "Trigger_Condition_List": [
                "Needs_Combination_PMTCT"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "ANC/PMTCT: Combination Option A or B?",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
