# Consider not dropping (after 2016?)

*Category: [Care cascade policy (90-90-90 era)](Model-Events-(campaign.json))*

After an agent drops out of ART (`HCTUptakePostDebut8`), this decision sends them straight back onto ART (`OnART1`) instead of out of care. The probability is 0 until 2016, then ramps 0.825 -> 0.9 over 2016-2019, representing the 90-90-90 push to retain people in treatment. The values are templated by the calibration marker `Values__KP__90_90_90_Dont_Drop_Out_of_ART`.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever"
                ],
                "Negative_Diagnosis_Event": "HCTUptakePostDebut3",
                "Positive_Diagnosis_Event": "OnART1",
                "Time_Value_Map": {
                    "Times": [
                        1990,
                        2016,
                        2017,
                        2018,
                        2019
                    ],
                    "Values": [
                        0,
                        0.825,
                        0.85,
                        0.875,
                        0.9
                    ],
                    "Values__KP__Time_Value_Map__KP__90_90_90_Dont_Drop_Out_of_ART": "<==marker"
                },
                "class": "HIVPiecewiseByYearAndSexDiagnostic"
            },
            "New_Property_Value": "",
            "Trigger_Condition_List": [
                "HCTUptakePostDebut8"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Consider not dropping (after 2016?)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
