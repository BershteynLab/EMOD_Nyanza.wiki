# OnPreART: state 0 (muxer, 182-day delay)

*Category: [Pre-ART](Model-Events-(campaign.json))*

Muxed 182-day (6-month) delay representing time spent enrolled in pre-ART care before the next decision, then broadcasts `OnPreART1`.

## Campaign JSON

```
{
    "BEGIN": "PRE-ART",
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Broadcast_Event": "OnPreART1",
                "Delay_Period_Constant": 182,
                "Delay_Period_Distribution": "CONSTANT_DISTRIBUTION",
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever",
                    "InterventionStatus:OnART",
                    "InterventionStatus:LinkingToART"
                ],
                "Muxer_Name": "PreART",
                "New_Property_Value": "InterventionStatus:OnPreART",
                "class": "HIVMuxer"
            },
            "Trigger_Condition_List": [
                "OnPreART0"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "OnPreART: state 0 (muxer, 182-day delay)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
