## Process Automation

**•	What actions can a workflow rule take?**

1. Create a task

2. Update fields on a record or parent record

3. Send an email using an email alert

4. Send Outbound Messages

**•	What rule criteria can fire a workflow rule?**

**•	What are the steps for an approval process?**

1. Initial Submission Actions, which is what happens when a record is submitted for approval.

2. Step Definition, or who should the records be routed to.

3. Final Rejection Actions, or what happens when a record is rejected.

4. Final Approval Actions, or what happens when a record is approved.

5. Recall Actions, or what happens when a record is recalled from the process.

**•	Who can edit an approval process once submitted?**

ONLY the Administrator.

**•	What actions/action types does a Process Builder Process have?**

1. Create a record

2. Update records

3. Email Alerts

4. Post to Chatter

5. Quick Actions (use an object-specific or global action to create a record, update a record, log a call, etc.)

6. Submit a Record for Approval Automatically

7. Flows

8. Processes

9. Quips

10. Call an Apex method to add customized funtionality

11. Send a Custom Notification

12. Send a Survey Invitation (must enable surveys first)

**•	What types of flows are there?**

1. Screen Flows

2. Autolaunched Flows

3. Platform Event-Triggered Flows

4. Scheduled Triggered Flows

5. Record-Triggered Flows

6. Other Types of Flows (users with the "Manage Flow" permission can create and edit flows)

## Metadata management

**•	What is a transaction?**

A collection of operations executed through a single interaction with the server.

**•	How can we track unauthorized org changes?**

Field Tracking History, and Audit Trail(paid version with more storage)

**•	What are the different ways of deploying metadata?**

❓ Change set

**•	What are the 4 sandbox types and their uses?**

Types:

1. Full Copy - fully copy of all records.

2. Partial Copy - partial copy of org records.

3. Developer - 200mb of storage(no copy)

4. Developer Pro - 1gb of storage(no copy)

Uses: 

1. You can preview sandboxes to test and explore features of an upcoming release approximately four weeks before all orgs are updated with the release.

2. Because it is a copy of a production org, you can prevent corrupting production data, or disrupting users when testing against the real data.

## Data Management

**•	What are the different ways we can import data?**

❓  Data import wizard

**•	What are the different ways we can export data?**

❓ Data loader, Export and Export All

**•	When exporting all data, are recycling bin records included?**

While using 'Export All' within the data loader, yes. The regular 'Export' does not include recycling bin records.


**•	How many records can we delete with Mass Delete Records?**

Up to 250 records.

**•	Can we transfer all of a user’s owned records to someone else?**

Yes, with Mass Transfer Records. Only certain standard object records and custom objects records can be transferred.


**•	What is an external id field used for?**

It is used for holding primary keys or other unique values that identify records in external systems. They preserve relationships across data migrations and prevent the creation of duplicate records by identifying those that are already in our org through matching external Id values.

## Data Visualization

**•	What are the report types?**

❓ Custom and standard

**•	What are the report formats?**

Tabular, Summary, Matrix, and Joined

**•	How many components can be on a dashboard at once?**

20 components

**•	Alchemy needs to create a contact sheet of Contact records. Which report format should they use?**

**•	Amplifire needs to compare and contrast Leads with Contacts. Which report format should they use?**

**•	Synergy needs to know how many employees are in Accounts from specific regions. Which report format should they use?**

**•	Vanquish needs to find out which regions have the most Opportunities coming from them. Which report format should they use?**

