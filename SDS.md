# SDS - Software Design Specification ✏️ 

This document will describe the Templates in which we manage the system architecture.
The document we will describe the structure of the various classes.
We will design the various components of the system(DataBase, users, Design the app pages, functionality), and the connections between them.

## Introduction Document Goals

<ul><li>Planning the system correctly and efficiently</li>
<li>Preparation of neat code divided into organized structures</li>
<li>Preparing an orderly structure so that we can write a neat code divided into organized structures</li>
<li>Check the correctness of the structure</li>
</ul>

The document describe:
<ol><li>Deployment Diagrams:</li>
The Uml modeling describe the Physical components that are designed for our application and the type of interfaces between them.
<li>CRC Cards & Class/Object Diagrams:</li>
Design "Chart" with 3-4 "CRC Cards" for the main classes in our app, a list of responsibilities and their relationships and also UML diagram describing the main relationships between the departments.
<li>Sequence Diagrams:</li>
Describes the interaction between the different parts of the system it will help us understand the functionality of the system.
<li>Persistence</li>
Design of the database: Create Tables of data retention tables and write Queries in sql to manage the data
<li>Non-functional Requirements</li>
Describe how the system design meets the non-functional requirements.
<li>Risk Management</li>
Describe the risks we face in developing the application.
<li> Security</li>
Describe how to secure our app.
<li>Initial Test Plan (optional)</li>
Develop user documentation in Wiki
<li>Wireframes</li>
Describe what characteristics of the system are planned to be tested and why it is sufficient. Describe how these tests will be performed.
</ol>

### Main Product Features & Capabilities


|The capabiltiy        |Risk level of not realizing the ability  |Description
| -------------|----------------- |:-------------:| 
|Login to the system|average|The TenPartners members need to be able to connect to the system with their permissions|
|Register to the system|average|The TenPartners members need to be able to register to the system and get their permissions|
|Vote for project|high|The TenPartners need the ability to vote for a project in order to influence the project's choice|
|Send message in the chat of the group|high|The TenPartners members need to be able to Communicate between them on the various projects|
|See message in the chat of the group|high|The TenPartners members need to be able to Communicate between them on the various projects|
|See the budget of the group|average|The TenPartners members need to be able to see their budget so that when they will vote to project they will know if it is possible to execute this project or not.|
|See the project description|low|The TenPartners members need to be able to see the project description in order to decide if to vote for the project.  |
|Update personal details|average|The TenPartners members need to be able to update their personal details|



## Related Documentation
- [Risk Management](./inception#risk-management)
- [[user manual]]
- [[sds]]
- [[SDS Review Summary]]

## UML Modeling
(Each diagram should come with a description section, discussing the various considerations leading to the suggested design)

### Deployment Diagrams

דיאגרמת הפצה- 
מכונות- מלבנים תלת מימדיים..

![Deployment Diagram](https://github.com/ayeletda/TenPartners/blob/master/Untitled%20Diagram.jpg)

### CRC Cards & Class Diagrams

ברמת מחלקות באפליקציה, להתמקד בשרת ובמחלקות שלו, 

### Behaviour : Sequence and/or State Diagrams

דיאגרמה אחת של התנהגות

### Persistence
The tables (underline is a primary key):
![tables](http://www.up2me.co.il/images/54122855.jpg)
ERD diagram:
![ERD](http://www.up2me.co.il/images/7969565.jpg)
*The primary key of a selected project is the primary key of an optional project, and project can be elected only if tenmember chooses to manage him.
 
TODO SQLשאילתות ובנוסף טפסי פרויקטים כשנקבל מבן

### Non-functional Requirements

לא פונקציונליות
ארכיטקטורה לעונה על דרישות לא פונקציונליות, למשל ציור של שרת יכול להראות שהאפליקציה בווב גם בלי שתהיה כך..


### Risk Management

:point_right: [Risk Management](https://github.com/ayeletda/TenPartners/wiki/inception#risk-management)

### Risk Management

| # | Risk's type | Risk | Probability   (P) | Severity   (S) | Weight (P*S) | Treatment / Prevention plan |
|---|----------|---------------|-----------|----------|-----------|---------------------------------------------------|
| 1 | Resources | project's budgeted resources (like money) are not enough. |    2 | 5 | 10 | Making a ballpark for the project and preparing contingency plans in case that it reduced. |
| 2 | Requirement | The application doesn't meet the customer's requirements. | 4 | 5 | 20 | Showing a prototype to the client for reduction and prevention surprises. |
| 3 | Requirement | The customer change requirements. | 1 | 4 | 4 | Showing a prototype to the client for reduction and prevention surprises. |
| 4 | Technology | Lower application performance –Problems and mismatch as a result of the updated versions of operating systems. | 2 | 3 | 6 | Pushing updates to the application and improvement of the code. |
| 5 | Technology | A complicated user interface to use. | 2 | 4 | 8 | Feedback and discussion group about the interface. |
| 6 | Estimation | Development time estimates were wrong. | 4 | 5 | 20 | Setting properties and basic features to the Publish of the application and adding the missing after the exit. |
| 7 | Development | The customer change requirements | 1 | 4 | 4 | Division of roles for couples so that, if one leaves will be who replaces him. |
| 8 | Development | The application doesn't handle with the load. | 3 | 4 | 12 | Finding out the maximum number of users that the client wants to be online simultaneously and taking a large measure of expected. |
| 9 | Development | Lack of knowledge in software so that we can't implement features. | 5 | 5 | 25 | Reading online materials and consultations with experienced people. |
| 10 | Development | Unfamiliarity with the development environment. | 3 | 3 | 9 | Reading online materials and consultations with experienced people. |

ניהול סיכונים- 2 נקודות אחרונות ולא לשכוח עדכון תכנית

#### Security

אין איזכור לא למחוק בנתיים

### Initial Test Plan (optional)

### Wireframes