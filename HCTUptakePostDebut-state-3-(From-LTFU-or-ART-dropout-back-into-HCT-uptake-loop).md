# HCTUptakePostDebut: state 3 (From LTFU or ART dropout back into HCT uptake loop)

*Category: [HCT uptake after debut](Model-Events-(campaign.json))*

Re-entry point for agents who dropped out of ART (`HCTUptakePostDebut3`) or were lost to follow-up from pre-ART/staging (`HCTUptakePostDebut9`): they are returned to the post-debut uptake loop and will re-decide whether to test.

## Campaign JSON

```
{
    "END": "HCT UPTAKE AFTER DEBUT",
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Choice_Names": [
                    "HCTUptakePostDebut0"
                ],
                "Choice_Probabilities": [
                    1
                ],
                "NOTE": "No Abort_States so we can churn from deep in the cascade",
                "New_Property_Value": "InterventionStatus:HCTUptakePostDebut",
                "class": "HIVRandomChoice"
            },
            "Trigger_Condition_List": [
                "HCTUptakePostDebut3",
                "HCTUptakePostDebut9"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "HCTUptakePostDebut: state 3 (From LTFU or ART dropout back into HCT uptake loop)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
