# OnART: state 2 (delay to dropout)

*Category: [ART](Model-Events-(campaign.json))*

Models time on treatment: exponential delay with mean 3650 days (10 years) before an ART dropout event (`OnART3`) fires. The muxer cancels the pending dropout if the agent's status changes.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Broadcast_Event": "OnART3",
                "Delay_Period_Distribution": "EXPONENTIAL_DISTRIBUTION",
                "Delay_Period_Exponential": 3650,
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever"
                ],
                "Intervention_Name": "On_ART",
                "Muxer_Name": "ARTDropoutDelay",
                "New_Property_Value": "InterventionStatus:OnART",
                "class": "HIVMuxer"
            },
            "Trigger_Condition_List": [
                "OnART1"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "OnART: state 2 (delay to dropout)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
