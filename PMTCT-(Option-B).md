# PMTCT (Option B)

*Category: [ANC and PMTCT](Model-Events-(campaign.json))*

PMTCT Option B (lifelong maternal ART regardless of CD4): `PMTCT` intervention with efficacy 0.96667. Closes the ANC/PMTCT block.

## Campaign JSON

```
{
    "END": "ANC and PMTCT",
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Efficacy": 0.96667,
                "class": "PMTCT"
            },
            "Trigger_Condition_List": [
                "Needs_Option_B"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "PMTCT (Option B)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
