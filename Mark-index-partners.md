# Mark index partners

*Category: [Individual Property Trackers](Model-Events-(campaign.json))*

Receives `CheckIfNewIndexPartners`: marks partners with `NewIndexPartners_Flag:Yes` (if not already flagged) so index-testing reach can be measured.

## Campaign JSON

```
{
    "Event_Name": "Mark index partners",
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "Intervention_List": [
                    {
                        "Broadcast_Event": "NewIndexPartners_Flag",
                        "New_Property_Value": "NewIndexPartners_Flag:Yes",
                        "class": "BroadcastEvent"
                    }
                ],
                "class": "MultiInterventionDistributor"
            },
            "Property_Restrictions_Within_Node": [
                {
                    "NewIndexPartners_Flag": "No"
                }
            ],
            "Trigger_Condition_List": [
                "CheckIfNewIndexPartners"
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
