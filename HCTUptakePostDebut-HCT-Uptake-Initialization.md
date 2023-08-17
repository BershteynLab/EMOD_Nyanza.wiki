
```
{
    "BEGIN": "HCT UPTAKE AFTER DEBUT",
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Broadcast_Event": "HCTUptakePostDebut0",
            "Disqualifying_Properties": [
                "InterventionStatus:LostForever",
                "InterventionStatus:OnART",
                "InterventionStatus:LinkingToART",
                "InterventionStatus:OnPreART",
                "InterventionStatus:LinkingToPreART",
                "InterventionStatus:ARTStaging"
            ],
            "New_Property_Value": "InterventionStatus:HCTUptakePostDebut",
            "class": "BroadcastEvent"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "HCTUptakePostDebut: HCT Uptake Initialization",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
