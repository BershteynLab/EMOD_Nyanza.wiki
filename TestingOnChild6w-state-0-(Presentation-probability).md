# TestingOnChild6w: state 0 (Presentation probability)

*Category: [Child 6-week testing](Model-Events-(campaign.json))*

Early Infant Diagnosis: at 6 weeks of age (`SixWeeksOld`), infants of HIV-positive mothers present for DNA-PCR testing with piecewise probability (0 in 2004 rising to 0.3365 by 2009, then held). Presenters go to the diagnostic test (`ARTStaging0`); the rest remain undiagnosed until other pathways catch them.

## Campaign JSON

```
{
    "BEGIN": "CHILD 6W TESTING",
    "END": "CHILD 6W TESTING",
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
                "New_Property_Value": "InterventionStatus:TestingOnChild6w",
                "Positive_Diagnosis_Event": "ARTStaging0",
                "Time_Value_Map": {
                    "Times": [
                        2004,
                        2005,
                        2006,
                        2008,
                        2009
                    ],
                    "Values": [
                        0,
                        0.03,
                        0.1,
                        0.2,
                        0.3365
                    ]
                },
                "class": "HIVPiecewiseByYearAndSexDiagnostic"
            },
            "Property_Restrictions_Within_Node": [
                {
                    "Accessibility": "Yes"
                }
            ],
            "Trigger_Condition_List": [
                "SixWeeksOld"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "TestingOnChild6w: state 0 (Presentation probability)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 2004,
    "class": "CampaignEventByYear"
}
```
