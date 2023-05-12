# PUGH CHART

## JUSTIFICATIONS FOR SCORE GIVEN


Design No. | Objective | Score Allocated | Justification for the Score
-- | -- | -- | --
1 | Safety | -- |  
Ease of Use | + |  
Portability | ++ |  
Use of Standard Parts | ++ | Reference
Cost | + |  
2 | Safety | ++ | It has less safety as compared to others as there is human hand is involed in it.
Ease of Use | + | It is difficult to use as we have to put our whole pressure on our leg to crush it.
Portability | + | It is difficult to swifft the machine from one place to another.
Use of Standard Parts | ++ | It has some parts which is difficult to make.
Cost | ++ | It is expensive compared to others.
3 | Safety | - | It has more safety as compared to others as there is no human part is involved.
Ease of Use | + | It is easy to use because the work is done by motor.
Portability | + | difficult to move from one place to anoter.
Use of Standard Parts | ++ |  
Cost | + | little expenisive as it contains metal bars
4 | Safety | Datum | It has less safety as compared to others as there is human leg is involed in it.
Ease of Use | Datum | It is difficult to use as we have to put our whole pressure on our hand to cut vegetable it.
Portability | Datum | easy to swift compared to others
Use of Standard Parts | Datum | it can made by reusing  parts
Cost | Datum | cheap as the parts are available.



## SELECTED DESIGN




## PRODUCT ARCHITECTURE




## FUNCTION CLUSTERING

  |   | Vegetable Cutter |   |   |  
-- | -- | -- | -- | -- | --
  |   |   |   |   |  
Handling the vegetable |   | Silicing vegetable |   | Controlling Unit | Storage
  |   |   |   |   |  
  |   |   |   | Switch on and switch off |  
Detect the vegetable |   | Provision to change the blades |   |   | Container to store the
  |   |   |   | Speed controller | vegetables after chopping
Hold the vegetable |   | Process termination indication |   |   | is done
  |   |   |   |   |  
  |   | Chopping |   |   |  
  |   |   |   |   |  
  |   | Cleaning the container |   |   |  
 
## INTERACTION BETWEEN SUBSYSTEMS

Handling the vegetable | Slicing the vegetable | Controlling unit | Storage
-- | -- | -- | --
Spatial | FALSE | FALSE | FALSE
Data | FALSE | TRUE | FALSE
Material | TRUE | FALSE | TRUE
  |   |   |  
Slicing the vegetable | Handling the vegetable | Controlling unit | Storage
Spatial | FALSE | FALSE | FALSE
Data | FALSE | TRUE | FALSE
Material | TRUE | FALSE | TRUE
  |   |   |  
Controlling unit | Handling the vegetable | Slicing the vegetable | Storage
Spatial | FALSE | FALSE | FALSE
Data | TRUE | TRUE | TRUE
Material | FALSE | FALSE | FALSE
  |   |   |  
Storage | Handling the vegetable | Slicing the vegetable | Controlling unit
Spatial | FALSE | FALSE | FALSE
Data | FALSE | FALSE | TRUE
Material | TRUE | TRUE | FALSE



