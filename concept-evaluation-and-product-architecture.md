##Pugh Chart
###Assigning Weights to the Objects.
|Design Objectives | Weights Assigned|
|-----------------|----------------|
|Safety|  5 |
|Ease of use| 8 |
|portability| 7 |
|Use of standard parts| 7 |
|cost| 9 |



|Design objectives| Weights |Design 1|Design 2|Design 3|Design 4|
|-----------------|-------|--------|--------|--------|--------|
|Safety|5|Datum|-|+|-|
|Ease of Use|8|Datum|++|+|+|
|Portability|7|Datum|0|0|0|
|Use of standard parts|7|Datum|++|-|+|
|Cost|9|Datum|-|++|+|
|Score(+)||0|34|27|22|
|Score(-)||0|13|8|8|
|Total||0|21|19|14|
## Justification for the scores given
### Design 1
|Design no.| Objective |Score Allocated |Justification for the score|
|----------|---------|---------------|---------------------------|
|01|Power consumption|0|Datum|
|02|Ease of use|0|Datum|
|03|Portability|0|Datum|
|04|Maintenance|0|Datum|
|05|Cost|0|Datum|
### Design 2
|Design no.| Objective |Score Allocated |Justification for the score|
|----------|---------|---------------|---------------------------|
|01|Power consumption|5|consume more power|
|02|Ease of use|8|it is tougher than the design 1|
|03|Portability|0|it is similar to design 1|
|04|Maintenance|7|High maintenance annually |
|05|Cost|9|budget is high than design 1|
### Design 3
|Design no.| Objective |Score Allocated |Justification for the score|
|----------|---------|---------------|---------------------------|
|01|Power consumption|6|consume more Electricity |
|02|Ease of use|5|it is complicated to use|
|03|Portability|0|it is similar to design 1|
|04|Maintenance|7|low maintenance|
|05|Cost|3|budget is high than design 1|
### Design 4
|Design no.| Objective |Score Allocated |Justification for the score|
|----------|---------|---------------|---------------------------|
|01|Power consumption|9|Consumes suitable power supply.|
|02|Ease of use|8|It has switch buttons therefore easily used.|
|03|Portability|0|it is similar to design 1|
|04|Maintenance|7|Low maintenance due to less electronic devices.|
|05|Cost|9|budget is high than design 1|
## Product Architecture
### Subsystems
The Sub-systems which are identified from the Function Clustering Chart are as follow
1. object handling unit

2.object dispensing

3.storage unit

4.interface unit


### Interaction Details
|Object Handling| Object dispensing |Storage Unit |Indication|
|-----------|-----------|-----------|------------|
|Spatial |YES|-- |-- |
|Data | -- |-- |YES|
|Material |Yes |--|--| 


|Object Dispensing| Object Handling |Storage Unit |Indication|
|-----------|-----------|-----------|------------|
|Spatial |Yes |-- |--|
|Data |--|--|Yes|
|Material |-- |Yes |--|


|Storage Unit |Object Handling |Object Dispensing |Indication|
|-----------|------------|----------|-----------|
|Spatial |--|YES |--|
|Data| Yes| -- | -- |
|Material |-- |Yes |--|


|Indication |Object Handling |Object Dispensing |Storage Unit|
|-----------|------------|----------|-----------|
|Spatial |--|--|YES|
|Data |Yes|--|--|
|Material|--|Yes| --|






 


 
