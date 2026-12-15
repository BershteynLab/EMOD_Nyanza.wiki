# ARTStaging: state 3 (draw blood)

*Category: [ART staging](Model-Events-(campaign.json))*

Simulates the blood draw for CD4 testing; on completion advances to the eligibility check (`ARTStaging4`).

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever",
                    "InterventionStatus:OnART",
                    "InterventionStatus:LinkingToART",
                    "InterventionStatus:OnPreART",
                    "InterventionStatus:LinkingToPreART"
                ],
                "Event_Or_Config": "Event",
                "New_Property_Value": "InterventionStatus:ARTStaging",
                "Positive_Diagnosis_Event": "ARTStaging4",
                "class": "HIVDrawBlood"
            },
            "Trigger_Condition_List": [
                "ARTStaging3"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "ARTStaging: state 3 (draw blood)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
