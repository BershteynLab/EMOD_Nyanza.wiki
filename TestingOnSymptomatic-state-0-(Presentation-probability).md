
```
{
    "BEGIN": "SYMPTOMATIC TESTING",
    "END": "SYMPTOMATIC TESTING",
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
                "Negative_Diagnosis_Event": "ARTStaging8",
                "New_Property_Value": "InterventionStatus:TestingOnSymptomatic",
                "Positive_Diagnosis_Event": "ARTStaging0",
                "Time_Value_Map": {
                    "Times": [
                        1990,
                        2004,
                        2005,
                        2006,
                        2007,
                        2008,
                        2009,
                        2010,
                        2011,
                        2012,
                        2013,
                        2014,
                        2015
                    ],
                    "Values": [
                        0.09,
                        0.14,
                        0.32,
                        0.45,
                        0.54,
                        0.55,
                        0.3,
                        0.52,
                        0.65,
                        0.65,
                        0.65,
                        0.65,
                        0.65
                    ]
                },
                "class": "HIVPiecewiseByYearAndSexDiagnostic"
            },
            "Actual_IndividualIntervention_Config__KP_Sympt_Link": "<-- MARKER",
            "New_Property_Value": "",
            "Trigger_Condition_List": [
                "NewlySymptomatic"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "TestingOnSymptomatic: state 0 (Presentation probability)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
