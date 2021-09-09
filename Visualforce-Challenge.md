## VF Challenge I
**Create a visualforce page to display a list of contacts with the firstname, lastname, phone, and email.**
### Christopher Dirkswager
```
<apex:page standardController="contact" recordSetVar="contacts" tabstyle="contact" sidebar="false">
	<apex:form >
    	<apex:pageBlock title="Contacts View">                   
      		<apex:pageBlockTable value="{!contacts}" var="a" id="li">
          		<apex:column value="{!a.name}"/>
          		<apex:column value="{!a.phone}"/>
          		<apex:column value="{!a.email}"/>
    	</apex:pageBlockTable>    
      	</apex:pageBlock>
	</apex:form>
</apex:page>
```



## VF Challenge II
**Create a page with a custom controller that displays the same details for the Contact object.**<br>
_As a bonus objective create a button that filters the results to just those in the state of California._
```

```

## VF Challenge III
**Display accounts and their related contacts.**<br>
_Bonus: Ability to cycle through accounts and display one at a time._


```

```

## VF Challenge IV
**Create a table that shows a paginated table of Contacts with buttons to cycle the Contacts viewed in the table. Use a custom controller.**<br>
_Bonus: Allow the page size to be controlled by the user._

```

```

## VF Challenge IV
**Modify your table to instead display the Department, Title, Phone, and a custom field of "{Contact Name} of {Account Name}", and allow this table to be edited.**

```

```
