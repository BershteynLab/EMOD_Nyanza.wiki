# ARTStaging: state 5 (random choice: Return for CD4 or LTFU)

*Category: [ART staging](Model-Events-(campaign.json))*

Decides whether an not-yet-eligible patient returns for their CD4 result (`ARTStaging6`) or is lost to follow-up (`HCTUptakePostDebut9`). Current probabilities are [1, 0]: everyone returns; the choice point is kept so the LTFU fraction can be reintroduced by calibration.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Choice_Names": [
                    "ARTStaging6",
                    "HCTUptakePostDebut9"
                ],
                "Choice_Probabilities": [
                    1,
                    0
                ],
                "Disqualifying_Properties": [
                    "InterventionStatus:LostForever",
                    "InterventionStatus:OnART",
                    "InterventionStatus:LinkingToART",
                    "InterventionStatus:OnPreART",
                    "InterventionStatus:LinkingToPreART"
                ],
                "New_Property_Value": "InterventionStatus:ARTStaging",
                "class": "HIVRandomChoice"
            },
            "Trigger_Condition_List": [
                "ARTStaging5"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "ARTStaging: state 5 (random choice: Return for CD4 or LTFU)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
