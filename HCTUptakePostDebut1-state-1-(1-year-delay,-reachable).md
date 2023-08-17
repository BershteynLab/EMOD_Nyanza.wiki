
```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Broadcast_Event": "HCTUptakePostDebut2",
                "Delay_Period_Distribution": "EXPONENTIAL_DISTRIBUTION",
                "Delay_Period_Exponential": 730,
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever",
                    "InterventionStatus:OnART",
                    "InterventionStatus:LinkingToART",
                    "InterventionStatus:OnPreART",
                    "InterventionStatus:LinkingToPreART",
                    "InterventionStatus:ARTStaging",
                    "InterventionStatus:HCTTestingLoop"
                ],
                "Muxer_Name": "HCTUptakePostDebut",
                "New_Property_Value": "InterventionStatus:HCTUptakePostDebut",
                "class": "HIVMuxer"
            },
            "Property_Restrictions_Within_Node": [
                {
                    "Accessibility": "Yes"
                }
            ],
            "Trigger_Condition_List": [
                "HCTUptakePostDebut1"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "HCTUptakePostDebut1: state 1 (1-year delay, reachable)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
