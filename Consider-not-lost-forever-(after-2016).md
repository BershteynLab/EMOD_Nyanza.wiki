# Consider not lost forever (after 2016?)

*Category: [Care cascade policy (90-90-90 era)](Model-Events-(campaign.json))*

When an agent would become lost-to-follow-up forever (`LostForever9`), this decision rescues them back onto ART (`OnART1`) instead. Probability is 0 before 2016 and 1 from 2016 on: after 2016 nobody becomes permanently lost to follow-up. Templated by the marker `Values__KP__90_90_90_Dont_Get_Lost_to_Follow_Up`.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever"
                ],
                "Negative_Diagnosis_Event": "LostForever0",
                "Positive_Diagnosis_Event": "OnART1",
                "Time_Value_Map": {
                    "Times": [
                        1990,
                        2016
                    ],
                    "Values": [
                        0,
                        1
                    ],
                    "Values__KP__90_90_90_Dont_Get_Lost_to_Follow_Up": "<==marker"
                },
                "class": "HIVPiecewiseByYearAndSexDiagnostic"
            },
            "New_Property_Value": "",
            "Trigger_Condition_List": [
                "LostForever9"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "Consider not lost forever (after 2016?)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
