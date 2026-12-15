# ANC/PMTCT: Less Effective PMTCT (sdNVP)

*Category: [ANC and PMTCT](Model-Events-(campaign.json))*

Applies the legacy single-dose nevirapine PMTCT regimen: `PMTCT` intervention with efficacy 0.66 against mother-to-child transmission.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Efficacy": 0.66,
                "class": "PMTCT"
            },
            "Trigger_Condition_List": [
                "Needs_sdNVP_PMTCT"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "ANC/PMTCT: Less Effective PMTCT (sdNVP)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
