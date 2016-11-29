Welcome to the Comparison Chain in C#

Problem: I would like to sort a collection of claims by multiple criteria in a conservative way. Like the Order By we have in SQl or LINQ. EX: Order by totalcharges, Revenuecode, etc

Solution: Creating decoupled compare classes might be a good solution. Mixing compare classes together in a single comparison chain class is the solution I'm introducing here.


Future Work: Make it more generic so It can be implemented by any type.
 
