# HCTUptakePostDebut: HCT Uptake Initialization

*Category: [HCT uptake after debut](Model-Events-(campaign.json))*

One-time 1990 initialization: broadcasts `HCTUptakePostDebut0` to every agent not already in the care cascade, kicking off the post-debut testing-uptake state machine for the initially seeded population.

## Campaign JSON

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
