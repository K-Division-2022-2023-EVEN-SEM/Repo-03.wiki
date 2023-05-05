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
|4|Storage|



Activity 3  : Interaction Details 

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>

Subsystem 1 | Subsystem 2 | Subsystem 3
-- | -- | --
Spatial | FALSE | FALSE
Data | TRUE | TRUE
Material | FALSE | FALSE
  |   |  
Subsystem 2 | Subsystem 1 | Subsystem 3
Spatial | FALSE | FALSE
Data | TRUE | FALSE
Material | FALSE | FALSE
  |   |  
Subsystem 3 | Subsystem 1 | Subsystem 2
Spatial | FALSE | FALSE
Data | TRUE | FALSE
Material | FALSE | TRUE

<!--EndFragment-->
</body>
</html>