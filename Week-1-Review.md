## SDLC

### What are the 8 Steps in SDLC?

1) Gather requirements
2) Analysis
3) Design
4) Development
5) Testing
6) User acceptance testing
7) Release
8) Maintenance 

### What Methodologies do we have for SDLC?

Big Bang Methodology, Waterfall Methodology, and Agile Methodology.

### What Frameworks do we have for Agile, besides eXtreme Programming?

Scrum, kanban, and scrumban.

### What are some pros and cons for the above Frameworks?

Scrum: 
Pros:
1. It is easier to find and fix mistakes.
2. You can adapt to changing client needs and input with short sprints.
3. Clients are involved in the process more often, leading to more desired results.

Cons:
1. Firm final deadlines are lacking, which can result into feature creep.
2. Strong commitments from each team member are required in order to succeed with Scrum.
3. Cost valuations and firm time limits are lacking, which can cause uncertainty.

Kanban:
Pros:
1. It is event driven instead of timeboxed.
2. It is persistent.
3. It allows for specialists, such as testers.

Cons:
1. Can get overcomplicated really easily.
2. Development issues if the board is not frequently updated.
3. Lacks a timing element, which can cause issues with project timelines.

### What are story points and what are they used for?

Story points are an estimate of difficulty for a given task that are used to calculate velocity during a sprint.

## SF Architecture & Data Modeling

### What is Salesforce?

Salesforce is the world’s #1 customer relationship management (CRM) platform that helps marketing, sales, commerce, service and IT teams to collaborate from anywhere.

### Describe the architecture Salesforce has.
* Software as a service (SaaS), a software distribution model where a cloud provider hosts applications and makes them available to users over the internet.

* Platform as a service (PaaS) is a category of cloud computing services that allows customers to utilize an existing computing platform and one or more applications without the complexity of building and maintaining the infrastructure typically associated with developing and launching an application.

### What is an ERD?

An Entity Relationship Diagram (ERD) is a type of flowchart that illustrates how entities relate to each other within a system.

### Name 4 standard objects and their typical use
1) Account - Represents an individual account, like an organization or person involved with your business(customers, competitors, partners, etc.)
2) Contact - Represents an individual person associated with an account.
3) Lead - Used for individuals who have expressed interest in your business, but have no qualified history and are unassociated with any account.
4) Opportunity - Typically represent a potential transaction between your company and an account.


### Where is the case-sensitive, 15 digit ID found?

It's found within the default ID field for every object recorded and is used internally, commonly used in reports and formulas.

### What is the difference between the 15 digit and 18 digit ID

The 15-digit ID is case-sensitive and is used internally with Salesforce. The 18-digit ID is the case-insensitive version used with external tools.

### Name 9 field data types.

Auto Number, Currency, Date/Time, Geolocation, Number, Picklist, Text Area, Text (Encrypted), URL 

### What can a picklist field be dependent on?

A picklist field can be dependent on another picklist. This allows the dependent picklist to be dynamically filtered based on the value selected in the controlling picklist. For example, the controlling picklist may be "color" and the dependent picklist "shade". The "shade" picklist would only display options that are shades of the specific color selected in the "color" picklist.

### What is the Schema Builder and what are some of the limitations it?

The Schema Builder is a robust data visualization tool within Salesforce in which you can also edit your data model. Some limitations are the inability to select fields like geolocation, inability to set field-level security, and inability to add a field to a page layout.

## Relationships and Intro to Security

### What kinds of relationships can be modeled in Salesforce?

- One to Many relationship (Master-Detail, Lookup, Hierarchical)
- Many to Many relationship (Using Junction object)

### What kinds of relationships exist in Salesforce using Relationship Fields?

- Lookup
- Master-Detail
- External Lookup

### What relationship is tightly coupled, and what are some limitations to it?

Master-Detail relationships are tightly coupled. Objects cannot be a detail in more than two Master-Detail relationships. Within each Master-Detail relationship there can only be 3 levels of Detail (child, grand-child, great grand-child) to the Master. Standard objects like Account can only be the Master, not the Detail in these relationships.

### What relationship is loosely coupled and what are some limitations to it?

Lookup relationships are loosely coupled. Roll-up summaries are not available in Lookup relationships. There is also no cascading-delete built into them.

### How is org level security controlled?

Org level security controls access to your org itself through profiles. Login hours and Login IP ranges are two common settings used to restrict when and where users can access your org.

### What levels of access can be set for object level security?

CRED/CRUD:
- Create
- Read
- Edit/Update
- Delete

You can also grant "View All" or "Modify All" access levels to an object for a given profile or permission set.

### What is a permission set and when would you use it?

A permission set is used to extend access from the profile access already available. For example, a Sales manager may need additional permissions compared to the standard Sales employee profile. Permission sets cannot be used to remove existing access, only to add it. 

## Security and UI Customization

### What does OWD stand for and what does it set?

OWD stands for Organization Wide Defaults, and it sets the default access that users have to each other's records.

### What is the role hierarchy?

Role hierarchies ensure managers have access to the same records as their subordinates. Each role in the hierarchy represents a level of data access that a user or group of users needs. 

### When should you use a sharing rule?

Sharing rules extend sharing access to users in public groups or roles. They can be used grant Read or Read/Edit access to specified records.

### How is a queue different than a public group?

Queue is a collection of records and a public group is a collection of Users.

### What tabs can be placed in an app?

There are 4 types of tabs that can be placed in an app:
* Standard object tabs
* Custom object tabs
* Web tabs
* Visualforce tabs

### Where can the placement and visibility of fields and related lists be controlled for any object?

The page layout.

### What is a record type?

Record types determine user accessibility and limit user visibility of business processes, page layouts and picklist values.

### What does the Lightning App Builder allow you to make?

The Lightning App Builder provides all the necessary tools and allows a user to create custom pages for the Salesforce mobile app and Lightning Experience.

### What are dynamic forms?

Dynamic forms allow for the customization and migration of fields and sections from page layouts as individual components into the Lightning App Builder. The developer can configure them and provide users of that page only the fields and sections they require.

### What are the different types of list views?

_Table View_ is the default display option for list views. Much like a spreadsheet, Table View display allows users to view data in rows, wraps text, resizes and sorts by any column.

_Kanban View_ visually summarizes data and permits updates by dragging and dropping cards as the user moves through the process to completion. Kanban View is particularly useful for improving visibility into your teams tasks while they are staged as records move through the process.

_Split View_ enables users to view a list and record side by side, which saves time by reducing the need to navigate between records and tabs.

Users can also pin list views to improve navigation. _Pinned list views_ enable users to access data faster and look up specific information.

### What are Quick Actions and what can they do?

_Quick Actions_ help smooth navigation and workflow by providing convenient access to relevant information. From defined functionality, Quick Actions can invoke Lightning components, flows, Visualforce pages, and canvas apps.

### What are the 2 types of quick actions and the difference between them?

### Object-specific quick actions

Object-specific actions have automatic relationships to other records. Users can quickly create or update records, log calls, send emails, and more in the context of a particular object. For example, you add an object-specift ic action on the Accounobject that creates contacts. If a user creates a contact with that action on the detail page for the Acme account, that new contact is associated with Acme.

### Global quick actions
You create global quick actions in a different place in Setup than object-specific actions. They’re called global actions because they can be put anywhere actions are supported. Users can log call details, create or update records, or send email, all without leaving the page they’re on.

### What action is context-aware?

Object-specific actions are context-aware.
