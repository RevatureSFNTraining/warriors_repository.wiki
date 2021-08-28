
------------------------
OBJECT
[X] Field  
---[X] Activity  
-----NOTES: notes go here.  

------------------------

ACCOUNT  
[X]  Walk Cost  
---[ ]This is the baseline. ??Can you set default values?? Or should this be its own object? I think that makes the most sense. 
-----NOTES: THis needs to be an object. account being the chil.d -- eh, not worth the effort. either way its wierd.   
-----NOTES: default values set.   
[X] CostLoyaltyDiscount  
---[X]Set default value 1.00??Can you set default values??  Value set to 0.00%
[X] N/A  
---[ ] on new account, check branch account #. If branch full throw error.(Trigger)  
-----NOTES: Although it is only logic>throw error, it requires a database query to view non-visible fields.

WALK  
[X] Priority  
---[ ]Auto calculated on new account. Oldest walk not complete gets checked.(TRIGGER)  
[X] Complete  
---[X]When complete checked(updated), lock all fields   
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
[ ][WALK>Priority] view/edit  
[ ][Walk>Complete] view  
[ ][Account>WalkCost] view/edit 
[ ][Account>>CostLoyaltyDiscount] view  
  
UberDog Walker  
[ ][WALK>Priority]  view  
[ ][Walk>Complete] view/edit  
[ ][Account>WalkCost] n/a  
[ ][Account>>CostLoyaltyDiscount] n/a  

UberDog Walker Organizer(PERMISSION SET)  
[ ][WALK>Priority]  view  
[ ][Walk>Complete] view/edit  
[ ][Account>WalkCost] n/a  
[ ][Account>>CostLoyaltyDiscount] n/a  
  
Sales Team  
[ ][WALK>Priority] view/edit  
[ ][Walk>Complete] view  
[ ][Account>WalkCost] view  
[ ][Account>>CostLoyaltyDiscount] view  
  
Marketing Team  
[ ][WALK>Priority] view  
[ ][Walk>Complete] view  
[ ][Account>WalkCost] view  
[ ][Account>>CostLoyaltyDiscount] view  
  
Operations Manager  
[ ][WALK>Priority] view/edit  
[ ][Walk>Complete] view/edit ----VALIDATION RULE> Operation Manager + Admin can update.  
[ ][Account>WalkCost] view  
[ ][Account>>CostLoyaltyDiscount] view  
  
CEO, UberDog  
[ ][WALK>Priority] view/edit  
[ ][Walk>Complete] view  
[ ][Account>WalkCost] view  
[ ][Account>>CostLoyaltyDiscount] view  

Administrator
[ ][WALK>Priority] view/edit  
[ ][Walk>Complete] view/edit
[ ][Account>WalkCost] view/edit 
[ ][Account>>CostLoyaltyDiscount] view/edit  