# ARTStaging: state 2 (Muxer to make sure only one entry per DT)

*Category: [ART staging](Model-Events-(campaign.json))*

A 1-day muxed delay that guarantees only one staging episode per diagnostic test, preventing double-entry when several pathways fire the same trigger. Then broadcasts `ARTStaging3`.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Broadcast_Event": "ARTStaging3",
                "Delay_Period_Constant": 1,
                "Delay_Period_Distribution": "CONSTANT_DISTRIBUTION",
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever",
                    "InterventionStatus:OnART",
                    "InterventionStatus:LinkingToART",
                    "InterventionStatus:OnPreART",
                    "InterventionStatus:LinkingToPreART"
                ],
                "Muxer_Name": "ARTStaging",
                "New_Property_Value": "InterventionStatus:ARTStaging",
                "class": "HIVMuxer"
            },
            "Trigger_Condition_List": [
                "ARTStaging2"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "ARTStaging: state 2 (Muxer to make sure only one entry per DT)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
