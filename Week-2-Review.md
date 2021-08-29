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
SELECT * FROM Opportunity;
```
**_Write a SOQL query to retrieve all Contacts with either 2 a’s or 2 e’s in the name._**

```
SELECT * FROM Contact WHERE Name CONTAINS '%a%' HAVING COUNT(*) = 2 OR Name CONTAINS '%e%' HAVING COUNT(*) = 2;
```
**_Write a SOQL query to retrieve all Accounts and their associated Contacts Opportunities in the system._**

```
SELECT id, name, (SELECT id FROM Contacts), (SELECT id FROM opportunities) FROM Account;
```

**_Write a SOQL query to retrieve total annual revenue of Accounts by rating, with no null values_**

```
SELECT annualrevenue FROM Account WHERE annualrevanue != null ORDER BY rating;
```

**_What are the DML operations?_**

Insert, update, upsert, delete, merge, undelete.

**_How can we perform a partial insertion of a collection of records?_**

By setting the `allOrNone` parameter to `false` in the database insert method. Ex. `Database.insert(list, false);`

**_What 2 methods are used to perform TCL?_**

`Savepoint sp = Database.setSavepoint();`

`Database.rollback(sp);`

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

@isTest

**_What is the annotation used for making a private method visible?_**

@testvisible

**_What are ways to create test data for test methods?_**

1. Loading data with a CSV file as a static resource then passing it into the loadData method of the test class.

2. Generating data through a test setup method declared with the @testSetup annotation. This test setup method will execute before each individual method, meaning the data only needs to be created once.

**_What is the parameter that controls access to your org for a test?_**

@isTest(SeeAllData = true | false)

**_What are the code coverage percentages?_**

Code coverage percentages show you what percentage of lines in your code have passed a given test and performed as expected. Salesforce requires at least 75% code coverage for code to be deployed into a production org, but the goal should always be 100% code coverage. Triggers are required to have at least 1% code coverage.

**_What are the testing best practices?_**

1. Positive - Ensure that the expected behavior occurs when the user correctly makes use of it. 

2. Negative - Ensure that in the case of incorrect uses, the correct errors are returned.

3. Single - Test that our code will execute correctly if a single record is passed in.

4. Bulk - Test that our code can handle up to 200 records being passed in and still execute correctly. Check if there is a point where our code cannot handle the records being passed in.

5. Restricted User Testing - Ensure that unauthorized users are not being given access to records or details that should be inaccessible to them.