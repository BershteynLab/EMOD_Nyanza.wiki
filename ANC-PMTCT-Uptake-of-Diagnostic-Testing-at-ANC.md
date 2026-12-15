# ANC/PMTCT: Uptake of Diagnostic Testing at ANC

*Category: [ANC and PMTCT](Model-Events-(campaign.json))*

When a woman reaches 12 weeks pregnant (`TwelveWeeksPregnant`), she accepts HIV testing at antenatal care with piecewise-by-year probability: 0 in 1990, ~0.09 in 2000, then a steep scale-up to 0.98 by 2011, matching the national PMTCT program rollout. Acceptance -> `Needs_PMTCT_Diagnostic_Test`.

## Campaign JSON

```
{
    "BEGIN": "ANC and PMTCT",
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
                "Interpolation_Order": 1,
                "New_Property_Value": "InterventionStatus:TestingOnANC",
                "Positive_Diagnosis_Event": "Needs_PMTCT_Diagnostic_Test",
                "Time_Value_Map": {
                    "Times": [
                        1990,
                        2000,
                        2001,
                        2002,
                        2003,
                        2004,
                        2005,
                        2006,
                        2007,
                        2008,
                        2009,
                        2010,
                        2011
                    ],
                    "Values": [
                        0.0,
                        0.09,
                        0.029,
                        0.075,
                        0.156,
                        0.313,
                        0.42,
                        0.545,
                        0.722,
                        0.84,
                        0.93,
                        0.97,
                        0.98
                    ]
                },
                "class": "HIVPiecewiseByYearAndSexDiagnostic"
            },
            "New_Property_Value": "",
            "Property_Restrictions_Within_Node": [
                {
                    "Accessibility": "Yes"
                }
            ],
            "Trigger_Condition_List": [
                "TwelveWeeksPregnant"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "ANC/PMTCT: Uptake of Diagnostic Testing at ANC",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
