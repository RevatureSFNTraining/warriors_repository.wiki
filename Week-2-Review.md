### Intro to Apex 

**_What are the different data types that exist within Apex?_**

Primitive Data Types: blob, boolean, date, time, datetime, decimal, double, id, integer, long, sobject, string

Non-Primitive Data Types: Lists, Sets, Maps, and Enum

**_What are the control-flow statements?_**

While loops, Do While Loops, For Loops, Condition Statements (If Statements, If-Else-If Statements, Switch Statements), List/Set For Loops

**_What is a method?_**

A block of code that represents behaviors.

**_What is a class?_**

A blueprint from which objects are created.

**_What kind of loops exist in Apex?_**

While loops, Do While Loops, For Loops, List/Set For Loops.

### SOQL, DML, & TCL

**_Write a SOQL query to retrieve all the Opportunities in the system._**
```
SELECT id FROM Opportunity
```

**_Write a SOQL query to retrieve all Contacts with either 2 a’s or 2 e’s in the name._**

**_Write a SOQL query to retrieve all Accounts and their associated Contacts Opportunities in the system._**

**_Write a SOQL query to retrieve total annual revenue of Accounts by rating, with no null values_**

**_What are the DML operations?_**

**_How can we perform a partial insertion of a collection of records?_**

**_What 2 methods are used to perform TCL?_**

### OOP Concepts, Exceptions, and Triggers

**_What are the 4 pillars of OOP?_**

Encapsulation, Abstraction, Inheritance, and Polymorphism

**_What is unique about an Inner Class?_**

Inner classes cannot contain static methods and variables. There can only be one layer, so inner classes cannot have their own inner class. The access modifier for an inner class can never be more permissive than its outer class.

**_Name as many exceptions as you can:_**

DMLException, QueryException, ListException, sObjectException, NullPointerException, TypeException, LimitException, IllegalArgumentException, InvalidParameterValueException

**_What are 4 important exception methods?_**

getCause(), getMessage(), getStackTraceString(), getTypeName()

**_What are our trigger best practices?_**

1. Use only one trigger per object then use control flow and trigger context variables to determine the invoking event and apply the appropriate logic.

2. Make logicless triggers - just use the trigger to call a handler class where the logic is contained.

3. "Bulkify" your triggers - design them to work with up to 200 records without violating governor limits. This can be done by keeping SOQL and DML out of any loops and by operating on collections of records, not individual ones.

4. Avoid writing recursive triggers. 

**_What are trigger events?_**

Trigger events are the actions that invoke triggers - the seven we can use are before insert, before update, before delete, after insert, after update, after delete, and after undelete

**_What are the 2 types of triggers?_**

Before triggers - Can be used to update or validate record values before a record is saved to the database.

After triggers - Can be used to make changes to other records (usually records in other objects) based on changes to the record involved in the trigger event.

**_What are trigger context variables?_**

There are 13 predefined trigger context variables that can be used to get information about the invoking event for a trigger and work with the records involved.

### Testing

**_What is the annotation used for declaring a method or class as part of a test?_**

**_What is the annotation used for making a private method visible?_**

**_What are ways to create test data for test methods?_**

**_What is the parameter that controls access to your org for a test?_**

**_What are the code coverage percentages?_**

**_What are the testing best practices?_**
