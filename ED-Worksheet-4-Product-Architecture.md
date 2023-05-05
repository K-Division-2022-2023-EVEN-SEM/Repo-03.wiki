Product Architecture-

Activity 2.1  : Functional Clustering 

||Vegetable Cutter||
|-|-|-|
|Handling the vegetable|Storage |Silicing vegetable |
|Hold vegetable|Container to store the vegetables after chopping is done|Accurate cutting|
|Detect vegetable||Speed controller|
|Switch on and switch off||Chopping|
|||Cleaning the container|
|||Process termination indication|


Activity 2.2  : Subsystem List

|SL. No.|Subsystem|
|---|----|
|1|Handling the vegetable|
|2|Slicing the vegetable|
|3|Controlling unit|
|4|Storage |



Activity 3  : Interaction Details 



Handling the vegetable | Slicing the vegetable| Controlling unit| Storage 
-- | -- | -- | --
Spatial | | |
Data | | Yes|
Material | Yes | | Yes
  |   |   |  
Slicing the vegetable| Handling the vegetable | Controlling unit|Storage 
Spatial |  |  | 
Data |  | Yes |
Material | Yes |  | Yes
  |   |   |  
Controlling unit| Handling the vegetable| Slicing the vegetable | Storage 
Spatial |  |  | 
Data | Yes  |  Yes | Yes 
Material | |  | 
  |   |   |  
Storage | Handling the vegetable| Slicing the vegetable|Controlling unit
Spatial | | |
Data |  |  | Yes 
Material | Yes | Yes |
