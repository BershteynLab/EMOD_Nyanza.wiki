# ARTStaging: state 6 (check eligibility for ART by CD4)

*Category: [ART staging](Model-Events-(campaign.json))*

CD4-based eligibility: patients with CD4 below the treatment threshold go to ART linking (`LinkingToART0`); the rest start pre-ART (WHO 2013-era guidelines) via `LinkingToPreART0`.

## Campaign JSON

```
{
    "END": "ART STAGING",
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever",
                    "InterventionStatus:OnART",
                    "InterventionStatus:LinkingToART",
                    "InterventionStatus:OnPreART",
                    "InterventionStatus:LinkingToPreART"
                ],
                "If_Active_TB": {
                    "Times": [
                        2005.917808
                    ],
                    "Values": [
                        350
                    ]
                },
                "If_Pregnant": {
                    "Times": [
                        2005.917808
                    ],
                    "Values": [
                        350
                    ]
                },
                "Negative_Diagnosis_Event": "LinkingToPreART0",
                "New_Property_Value": "InterventionStatus:ARTStaging",
                "Positive_Diagnosis_Event": "LinkingToART0",
                "Threshold": {
                    "Times": [
                        2001.084932,
                        2011.835616,
                        2014.419178
                    ],
                    "Values": [
                        200,
                        350,
                        500
                    ]
                },
                "class": "HIVARTStagingByCD4Diagnostic"
            },
            "Trigger_Condition_List": [
                "ARTStaging6"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "ARTStaging: state 6 (check eligibility for ART by CD4)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
