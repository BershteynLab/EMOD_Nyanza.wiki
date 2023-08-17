
```
{
    "BEGIN": "HCT TESTING LOOP",
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Broadcast_Event": "HCTTestingLoop1",
                "Delay_Period_Distribution": "EXPONENTIAL_DISTRIBUTION",
                "Delay_Period_Exponential": 730,
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever",
                    "InterventionStatus:OnART",
                    "InterventionStatus:LinkingToART",
                    "InterventionStatus:OnPreART",
                    "InterventionStatus:LinkingToPreART",
                    "InterventionStatus:ARTStaging"
                ],
                "Muxer_Name": "HCTTestingLoop",
                "New_Property_Value": "InterventionStatus:HCTTestingLoop",
                "class": "HIVMuxer"
            },
            "Trigger_Condition_List": [
                "HCTTestingLoop0"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "HCTTestingLoop: state 0 (delay to next HCT)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
