# OnART: state 0 (muxer and delay)

*Category: [ART](Model-Events-(campaign.json))*

Muxed initiation delay: uniform 31-120 days between linking and actually starting treatment (queueing at the clinic), then broadcasts `OnART1`.

## Campaign JSON

```
{
    "BEGIN": "ART",
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Broadcast_Event": "OnART1",
                "Delay_Period_Distribution": "UNIFORM_DISTRIBUTION",
                "Delay_Period_Max": 120,
                "Delay_Period_Min": 31,
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever"
                ],
                "Muxer_Name": "OnART",
                "New_Property_Value": "InterventionStatus:OnART",
                "class": "HIVMuxer"
            },
            "Trigger_Condition_List": [
                "OnART0"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "OnART: state 0 (muxer and delay)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
