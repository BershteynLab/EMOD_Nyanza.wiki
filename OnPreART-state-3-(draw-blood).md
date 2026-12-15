# OnPreART: state 3 (draw blood)

*Category: [Pre-ART](Model-Events-(campaign.json))*

Blood draw for pre-ART patients' CD4 count; advances to `OnPreART4`.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever",
                    "InterventionStatus:OnART",
                    "InterventionStatus:LinkingToART"
                ],
                "Event_Or_Config": "Event",
                "New_Property_Value": "InterventionStatus:OnPreART",
                "Positive_Diagnosis_Event": "OnPreART4",
                "class": "HIVDrawBlood"
            },
            "Trigger_Condition_List": [
                "OnPreART3"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "OnPreART: state 3 (draw blood)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
