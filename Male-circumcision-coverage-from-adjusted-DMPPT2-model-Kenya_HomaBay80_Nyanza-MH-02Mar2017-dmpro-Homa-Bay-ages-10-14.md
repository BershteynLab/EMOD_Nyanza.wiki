# Male circumcision coverage from adjusted DMPPT2 model Kenya_HomaBay80_Nyanza MH 02Mar2017 dmpro: Homa Bay ages 10-14

*Category: [Male circumcision](Model-Events-(campaign.json))*

Medical (VMMC) circumcision scale-up for Homa Bay (node 1) males aged 10-14. A `ReferenceTrackingEventCoordinator` tracks monthly coverage against a time-value map from 2008 onward, applying the `MaleCircumcision` intervention to uncircumcised males as coverage rises. Coverage trajectory is from the adjusted DMPPT2 model (Kenya_HomaBay80_Nyanza MH, 02Mar2017 dmpro).

## Campaign JSON

```
{
    "Event_Coordinator_Config": {
        "Intervention_Config": {
            "Cost_To_Consumer": 0.0,
            "Distributed_Event_Trigger": "Program_VMMC",
            "class": "MaleCircumcision"
        },
        "Target_Age_Max": 14.99999,
        "Target_Age_Min": 10,
        "Target_Demographic": "ExplicitAgeRangesAndGender",
        "Target_Gender": "Male",
        "Time_Value_Map": {
            "Times": [
                2008,
                2009,
                2010,
                2011,
                2012,
                2013,
                2014,
                2015,
                2016,
                2017,
                2018,
                2019,
                2020,
                2099
            ],
            "Values": [
                0.117826055379433,
                0.122068574881228,
                0.165734787771475,
                0.226133262841728,
                0.336524160453473,
                0.367601201225551,
                0.471086752277607,
                0.506190472936844,
                0.475607223537542,
                0.489228844396944,
                0.588525800440708,
                0.740599127081007,
                0.801857877001134,
                0.801857877001134
            ]
        },
        "Update_Period": 30.4166666666667,
        "class": "ReferenceTrackingEventCoordinator"
    },
    "Event_Name": "Male circumcision coverage from adjusted DMPPT2 model Kenya_HomaBay80_Nyanza MH 02Mar2017 dmpro: Homa Bay ages 10-14",
    "Nodeset_Config": {
        "Node_List": [
            1
        ],
        "class": "NodeSetNodeList"
    },
    "Start_Year": 1975,
    "class": "CampaignEventByYear"
}
```
