# OnPreART: state 1 (random choice: pre-ART or LTFU)

*Category: [Pre-ART](Model-Events-(campaign.json))*

At each 6-month pre-ART visit, the agent either stays engaged (advance to eligibility check `OnPreART2`, probability 0.75) or drops out (`HCTUptakePostDebut9`, probability 0.25). Templated by `Choices__KP_PreART_Loss`.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Choice_Names": [
                    "HCTUptakePostDebut9",
                    "OnPreART2"
                ],
                "Choice_Probabilities": [
                    0.25,
                    0.75
                ],
                "Choices__KP_PreART_Loss": "<-- MARKER",
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever",
                    "InterventionStatus:OnART",
                    "InterventionStatus:LinkingToART"
                ],
                "New_Property_Value": "InterventionStatus:OnPreART",
                "class": "HIVRandomChoice"
            },
            "Trigger_Condition_List": [
                "OnPreART1"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "OnPreART: state 1 (random choice: pre-ART or LTFU)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
