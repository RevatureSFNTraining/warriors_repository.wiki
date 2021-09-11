# Webdev

### HTML
### CSS
### JS

### Visualforce

**What is Visualforce?**  
Visualforce is a web development framework that enables developers to build sophisticated, custom user interfaces for mobile and desktop apps that can be hosted on the Lightning Platform. You can use Visualforce to build apps that align with the styling of Lightning Experience, as well as your own completely custom interface.

**What are the 4 different controller types? What does each controller do/represent?**  
* Standard controller - Pre-built controllers that are automatically created for both standard and custom objects. They contain a set of common methods like saving or deleting records.
* Standard set/list controller - Similar to standard controllers, but these allow you to interact with groups of records instead of just one. These are available for some common standard objects as well as every custom object. They contain additional methods for traversing pages of records - first, next, previous, last.
* Custom controller - While it is a best practice to use standard controllers when possible, sometimes they do not provide all of the functionality needed. In these cases, you can write a custom controller as an Apex class in which you can declare custom methods. When using a custom controller, it is necessary to perform record retrieval through SOQL queries as the records will not be “pre-loaded”.
* Controller extension - Controller extensions extend or, in some cases, override the functionality of a standard or custom controller. Multiple extensions can be used for a single page by comma-separating them in the extensions attribute of the apex:page tag

**What is the difference between a controller and a controller extension?**  
  
Every Visualforce page is required to have a controller by definition, but may not need any extensions. While there can only be one controller per Visualforce page, there is no limit on the number of controller extensions that can extend the controller. Controller extensions are used when you would like to maintain some of the actions of the standard or custom controller, but override at least one of them or add new actions. 

**What is expression syntax?**  

Expression syntax is the format used to notify the framework that the enclosed value is not meant literally, but is a reference to another value. It is used to include static resources and to indicate action or data binding. The syntax is:
* Static resource : {!$Resource.resourceName}
* Action binding: {!methodName}
* Data binding: {!variableName}

**What is data binding? What is action binding? What is the difference between the 2?**
* Data binding is the act of coupling a variable in a controller to a value on the Visualforce page through expression syntax. It is considered double binding, meaning that changes to the value/variable on either the page or the controller will affect the other.
* Action binding is the act of coupling a method inside a page’s controller to an event on the page through expression syntax. It allows you to define method behaviors in the controller and be able to make use of them on a Visualforce page.

**What is included in the view state?**  

The view state contains the hidden data describing the size, type, name, and value of components on your Visualforce page, the values of fields on the page, and objects returned by your declared controller.

**What does the transient keyword do?**  

When variables are declared with the transient keyword, they are not included in the view state, but are instead instance variables. These instance variables will not be saved, but are remade with each page refresh. The transient keyword is an important tool for performance of Visualforce pages as they reduce the size of the view state (larger view states lead to slower server response times).

**What is dynamic visualforce?**  

* Dynamic Visualforce allows us to implement components that behave differently based on certain parameters. This is achieved by using the <apex:dynamicComponent> tag, with the attribute componentValue set to an expression-syntax formatted method name in the controller. 
* An alternate way to achieve dynamic Visualforce is through dynamic bindings, following the format {!reference[expression]} in which the ‘reference’ evaluates to an sObject instance, Apex class, or global variable and the ‘expression’ evaluates to a string that is the name of a field, or a related object. If a related object is returned, it can be used to recursively select fields or further related objects.

**What is SLDS? How do you enable it for your page?**  

The Salesforce Lightning Design System (SLDS) helps you build applications with the look and feel of Lightning Experience without having to write any CSS. To use SLDS in a Visualforce page:  
* Add <apex:slds /> below the opening <apex:page> tag
* Set the <apex:page> applyBodyTag or applyHTMLTag attribute to false
* Wrap your code in a scoping class, `<div class=”slds-scope”>...</div>`

**How do you apply the SLDS grid system?**
* Add a grid container by setting an element’s class = “slds-grid”
* Add column elements with class = “slds-col” inside the grid container
