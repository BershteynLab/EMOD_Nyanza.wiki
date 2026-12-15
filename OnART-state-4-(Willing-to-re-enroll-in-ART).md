# OnART: state 4 (Willing to re-enroll in ART?)

*Category: [ART](Model-Events-(campaign.json))*

After dropping out, the agent either re-enters the testing/uptake loop and can re-enroll (`HCTUptakePostDebut8`, current probability 1) or becomes permanently lost (`LostForever9`, current probability 0). Kept as a choice point so calibration can reintroduce permanent dropout. Closes the ART block.

## Campaign JSON

```
{
    "END": "ART",
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Choice_Names": [
                    "HCTUptakePostDebut8",
                    "LostForever9"
                ],
                "Choice_Probabilities": [
                    1,
                    0
                ],
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever"
                ],
                "New_Property_Value": "InterventionStatus:OnART",
                "class": "HIVRandomChoice"
            },
            "Trigger_Condition_List": [
                "OnART3"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "OnART: state 4 (Willing to re-enroll in ART?)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
