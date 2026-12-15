# Consider immediate ART (after 2016?) - Female

*Category: [Care cascade policy (90-90-90 era)](Model-Events-(campaign.json))*

Implements the 2016 WHO 'treat all' guideline for women. When a newly diagnosed woman reaches `ARTStaging9`, she is sent directly onto ART (`OnART1`) rather than into CD4-based staging, with probability ramping 0.9 -> 0.95 over 2016-2018. Before 2016 the probability is 0 (staging proceeds by CD4). Templated by `Values__KP__90_90_90_ENROLL_ART_HCT_TESTING_LOOP`.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever",
                    "InterventionStatus:OnART"
                ],
                "Negative_Diagnosis_Event": "ARTStaging1",
                "New_Property_Value": "InterventionStatus:HCTTestingLoop",
                "Positive_Diagnosis_Event": "OnART1",
                "Time_Value_Map": {
                    "Times": [
                        1990,
                        2016,
                        2017,
                        2018
                    ],
                    "Values": [
                        0,
                        0.9,
                        0.925,
                        0.95
                    ],
                    "Values__KP__90_90_90_ENROLL_ART_HCT_TESTING_LOOP": "<==marker"
                },
                "class": "HIVPiecewiseByYearAndSexDiagnostic"
            },
            "New_Property_Value": "",
            "Target_Demographic": "ExplicitGender",
            "Target_Gender": "Female",
            "Trigger_Condition_List": [
                "ARTStaging9"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Consider immediate ART (after 2016?) - Female",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
