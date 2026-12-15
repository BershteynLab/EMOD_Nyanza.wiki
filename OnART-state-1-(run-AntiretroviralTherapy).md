# OnART: state 1 (run AntiretroviralTherapy)

*Category: [ART](Model-Events-(campaign.json))*

Applies the `AntiretroviralTherapy` intervention (`ART_Is_Active_Against_Mortality_And_Transmission=1`): suppresses viral load, reducing both mortality and infectiousness. The ART efficacy and viral-setpoint values live in config.json.

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Actual_IndividualIntervention_Config": {
                "ART_Is_Active_Against_Mortality_And_Transmission": 1,
                "Intervention_Name": "On_ART",
                "New_Property_Value": "InterventionStatus:OnART",
                "class": "AntiretroviralTherapy"
            },
            "New_Property_Value": "",
            "Trigger_Condition_List": [
                "OnART1"
            ],
            "class": "NodeLevelHealthTriggeredIV"
        },
        "class": "StandardInterventionDistributionEventCoordinator"
    },
    "Event_Name": "OnART: state 1 (run AntiretroviralTherapy)",
    "Nodeset_Config": {
        "class": "NodeSetAll"
    },
    "Start_Year": 1990,
    "class": "CampaignEventByYear"
}
```
