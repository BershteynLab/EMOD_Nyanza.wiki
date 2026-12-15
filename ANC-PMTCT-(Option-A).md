# ANC/PMTCT (Option A)

*Category: [ANC and PMTCT](Model-Events-(campaign.json))*

PMTCT Option A (maternal zidovudine + infant nevirapine): `PMTCT` intervention with efficacy 0.9.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Efficacy": 0.9,
                "class": "PMTCT"
            },
            "Trigger_Condition_List": [
                "Needs_Option_A"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "ANC/PMTCT (Option A)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
