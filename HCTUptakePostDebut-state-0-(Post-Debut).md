# HCTUptakePostDebut: state 0 (Post-Debut?)

*Category: [HCT uptake after debut](Model-Events-(campaign.json))*

Gate that checks whether the agent is sexually active (post-debut). Agents that are post-debut advance to `HCTUptakePostDebut1`; pre-debut agents stay parked here until the trigger fires again.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Event_Or_Config": "Event",
                "Positive_Diagnosis_Event": "HCTUptakePostDebut1",
                "class": "STIIsPostDebut"
            },
            "Trigger_Condition_List": [
                "HCTUptakePostDebut0"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "HCTUptakePostDebut: state 0 (Post-Debut?)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
