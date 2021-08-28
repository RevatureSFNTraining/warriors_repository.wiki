
------------------------
OBJECT
[X] Field  
---[X] Activity  
-----NOTES: notes go here.  

------------------------

ACCOUNT  
[X]  Walk Cost  
---[X]This is the baseline. ??Can you set default values?? Or should this be its own object? I think that makes the most sense. 
-----NOTES: THis needs to be an object. account being the chil.d -- eh, not worth the effort. either way its wierd.   
-----NOTES: default values set.   
[X] CostLoyaltyDiscount  
---[X]Set default value 1.00??Can you set default values??  Value set to 0.00%
[X] N/A  
---[ ] on new account, check branch account #. If branch full throw error.(Trigger)  
-----NOTES: Although it is only logic>throw error, it requires a database query to view multiple fields.

WALK  
[X] Priority  
---[ ]Auto calculated on new account. Oldest walk not complete gets checked.(TRIGGER)  
---[ ]Set up dynamic field visibility on walk lightning page to popup priority message.
[X] Complete  
---[X]When complete checked(updated), lock all fields(sharing rules validation)  
---[ ]Send update to transactions(TRIGGER)  

Transaction  
[  ] N/A  
----[ ] On new Transaction update Account: CostLoyaltyDiscount based on # transactions(TRIGGER)  

----------------------  

PROFILE  
[Object>Field] Visibility Rules  
NOTES:: field-level security.  
 
---------------------------  

VP, Sales @ Marketing  
[X][WALK>Priority] view/edit  
[X][Walk>Complete] view  
[X][Account>WalkCost] view/edit 
[X][Account>>CostLoyaltyDiscount] view  
  
UberDog Walker  
[X][WALK>Priority]  view  
[X][Walk>Complete] view/edit  
[X][Account>WalkCost] n/a  
[X][Account>>CostLoyaltyDiscount] n/a  

UberDog Walker Organizer(PERMISSION SET)  
[X][WALK>Priority]  view  
[X][Walk>Complete] view/edit  
[X][Account>WalkCost] n/a  
[X][Account>>CostLoyaltyDiscount] n/a  
  
Sales Team  
[X][WALK>Priority] view/edit  
[X][Walk>Complete] view  
[X][Account>WalkCost] view  
[X][Account>>CostLoyaltyDiscount] view  
  
Marketing Team  
[X][WALK>Priority] view  
[X][Walk>Complete] view  
[X][Account>WalkCost] view  
[X][Account>>CostLoyaltyDiscount] view  
  
Operations Manager  
[X][WALK>Priority] view/edit  
[X][Walk>Complete] view/edit 
---[ ]VALIDATION RULE> Operation Manager + Admin can update.  
[X][Account>WalkCost] view  
[X][Account>>CostLoyaltyDiscount] view  
  
CEO, UberDog  
[X][WALK>Priority] view/edit  
[X][Walk>Complete] view  
[X][Account>WalkCost] view  
[X][Account>>CostLoyaltyDiscount] view  

Administrator
[X][WALK>Priority] view/edit  
[X][Walk>Complete] view/edit
[X][Account>WalkCost] view/edit 
[X][Account>>CostLoyaltyDiscount] view/edit  