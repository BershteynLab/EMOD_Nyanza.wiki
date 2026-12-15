# ARTStaging: state 4 (check eligibility for ART, CD4 agnostic)

*Category: [ART staging](Model-Events-(campaign.json))*

Pre-2010-style eligibility check that ignores CD4 (all symptomatic/low-CD4 patients eligible): eligible -> `LinkingToART0`; not yet eligible -> `ARTStaging5` (return later for CD4-based assessment).

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Adult_By_Pregnant": {
                    "Times": [
                        2014.419178
                    ],
                    "Values": [
                        1
                    ]
                },
                "Adult_By_TB": {
                    "Times": [
                        2011.835616
                    ],
                    "Values": [
                        1
                    ]
                },
                "Adult_By_WHO_Stage": {
                    "Times": [
                        2001.084932,
                        2011.835616
                    ],
                    "Values": [
                        4,
                        3
                    ]
                },
                "Adult_Treatment_Age": 10,
                "Child_By_TB": {
                    "Times": [
                        2014.419178
                    ],
                    "Values": [
                        1
                    ]
                },
                "Child_By_WHO_Stage": {
                    "Times": [
                        2001.084932,
                        2005.917808
                    ],
                    "Values": [
                        4,
                        3
                    ]
                },
                "Child_Treat_Under_Age_In_Years_Threshold": {
                    "Times": [
                        2001.084932,
                        2005.917808,
                        2014.419178
                    ],
                    "Values": [
                        1,
                        5,
                        10
                    ]
                },
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever",
                    "InterventionStatus:OnART",
                    "InterventionStatus:LinkingToART",
                    "InterventionStatus:OnPreART",
                    "InterventionStatus:LinkingToPreART"
                ],
                "NOTE1": "Threshold for adult vs child guidelines",
                "Negative_Diagnosis_Event": "ARTStaging5",
                "New_Property_Value": "InterventionStatus:ARTStaging",
                "Positive_Diagnosis_Event": "LinkingToART0",
                "class": "HIVARTStagingCD4AgnosticDiagnostic"
            },
            "Trigger_Condition_List": [
                "ARTStaging4"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "ARTStaging: state 4 (check eligibility for ART, CD4 agnostic)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
