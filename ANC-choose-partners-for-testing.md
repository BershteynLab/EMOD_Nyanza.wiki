# ANC choose partners for testing

*Category: [Individual Property Trackers](Model-Events-(campaign.json))*

Partner-notification support for ANC: when a woman aged 15-40 is tested at ANC (`Needs_PMTCT_Diagnostic_Test`), select up to 2 current partners (prioritizing the longest relationship, minimum 0.05 years) and broadcast `CheckIfANCPartners` to them.

## Campaign JSON

```
{
    "Event_Name": "ANC choose partners for testing",
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Intervention_Config": {
                    "Broadcast_Event": "CheckIfANCPartners",
                    "class": "BroadcastEvent"
                },
                "Maximum_Partners": 2,
                "Minimum_Duration_Years": 0.05,
                "New_Property_Value": "",
                "Prioritize_Partners_By": "LONGER_TIME_IN_RELATIONSHIP",
                "Relationship_Types": [],
                "class": "InterventionForCurrentPartners"
            },
            "Target_Age_Max": 40,
            "Target_Age_Min": 15,
            "Target_Demographic": "ExplicitAgeRangesAndGender",
            "Target_Gender": "Female",
            "Trigger_Condition_List": [
                "Needs_PMTCT_Diagnostic_Test"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
