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

## לא למחוק לי בבקשה את העברית - לא לשכוח לתקן את הנקודות הבאות לפי השרטוטים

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

לכל אחד: האם התרשים ברור ופשוט? האם יש עקיבות לדרישות ולסיכונים? האם הוא מביא לידי ביטוי שיקולים שונים? רמת הפירוט בתיכון

**עקיבות**: בהמשך למבוא, לכל דיאגראמה שבחרתם לשרטט בסעיפים הבאים הסבירו במידת הצורך את הרכיבים המופיעים בה ופרטו על אלו דרישות וסיכונים ממפרט הדרישות היא עונה. בד"כ יש להראות שכל הדרישות מכוסות ע"י התיכון, אך אנו נסתפק בעיקריות שבהן

### Deployment Diagram

![Deployment Diagram](https://github.com/ayeletda/TenPartners/blob/master/Deployment%20Diagram.png)

ספקו לפחות: דיאגראמת UML אחת המתארת את הרכיבים הפיסיים (כגון dll, exe, jar) שמתוכננים למוצר שלכם ואת סוג הממשקים ביניהם. את הדיאגרמות יש להכין במוצר ייעודי ל-UML, לשמור את תוכנו ולייצא ממנו תמונות של דיאגרמות הניתנות להצגה בויקי. בנוסף לתרשים יש לתאר בקצרה את הרכיבים השונים ולצרף דיון באשר לשיקולים העיקריים בבחירתם (ראו עקיבות לעיל).

בפרט דיאגרמה זו צריכה להיות מפורטת וטכנית יותר מאשר זו שהגשתם במשימה ראשונה של הצעת הפרויקט.

XXXXXXXXXXXXXXXXXXXXXXXXX

### CRC Cards & Class Diagrams

![Class Diagram](https://github.com/ayeletda/TenPartners/blob/master/Class%20Diagram.png)

XXXXXXXXXXXXXXXXX

![CRC Cards](https://github.com/ayeletda/TenPartners/blob/master/CRC%20cards.png)

The main classes of the application are Admin, TenMember, BoardProject and ProjectForVote.

XXXXXXXXXXXXXXXXX

### Behaviour : Sequence and/or State Diagrams

The following sequence diagrams show the interaction between different parts of the system while performing some functionalities.

![Sequence Diagram 1](https://github.com/ayeletda/TenPartners/blob/master/Sequence%20Diagram%201.png)

This diagram shows the interaction between the user, the login screen and the DB, while performing login/logout.

![Sequence Diagram 2](https://github.com/ayeletda/TenPartners/blob/master/Sequence%20Diagram%202.png)

This diagram shows the interaction between the user, the chat screen and the DB, while performing writing a comment or watching existing ones.

### Persistence
The tables (underline is a primary key):
![tables](http://www.up2me.co.il/images/54122855.jpg)
ERD diagram:
![ERD](http://www.up2me.co.il/images/7969565.jpg)
*The primary key of a selected project is the primary key of an optional project, and project can be elected only if tenmember chooses to manage him.

### Non-functional Requirements

לא פונקציונליות
ארכיטקטורה לעונה על דרישות לא פונקציונליות, למשל ציור של שרת יכול להראות שהאפליקציה בווב גם בלי שתהיה כך..


### Risk Management

:point_right: [Risk Management](https://github.com/ayeletda/TenPartners/wiki/inception#risk-management)

### Risk Management

| # | Risk's type | Risk | Probability   (P) | Severity   (S) | Weight (P*S) | Prevention program | Treatment program |
|-|---|------|-------|-------|--------|-----------------------------------------|-------------------------------------------|
| 1 | Resources | project's budgeted resources (like money) are not enough. | 2 | 2 | 4 | By design and understanding all parts of the system in depth we reestimated the expenses of the project and updated the client about additional costs in case he wants to upgrade the product (Such increased storage volume) | Raising money or checking where can download future costs. |
| 2 | Requirement | The application doesn't meet the customer's requirements. | 1 | 3 | 3 | We showed a prototype of the design to the client and explained the functionality with it. We asked the customer what he wanted to improve or change.| Reaching agreement on a basic design that will not change during the project and allowing for discussions, improvements, and changes to some of the design.|
| 3 | Requirement | The customer change requirements. | 1 | 2 | 2 | We showed a prototype of the design to the client and explained the functionality with it. We asked the customer what he wanted to improve or change. | Allowing for discussions, improvements, and changes to some of the design.|
| 4 | Technology | Lower application performance – Problems and mismatch as a result of the updated versions of operating systems. | 2 | 1 | 2 | By design and understanding the application performance we read and inquired about the platforms we will use.| Pushing updates to the application and improvement of the code. |
| 5 | Technology | A complicated user interface to use. | 2 | 2 | 4 | By design and understanding all parts of the system in depth we designed the interface to make it as user-friendly as possible | Feedback and discussion group about the interface. |
| 6 | Estimation | Development time estimates were wrong. | 3 | 2 | 6 | By design and understanding all parts of the system in depth we reestimated the duration of the project | Setting properties and basic features to the Publish of the application and adding the missing after the exit. |
| 7 | Development | One of the crew members leaves | 1 | 1 | 1 | Division of responsibility for each design part for couples so that in the event that one of the staff members leaves, there will be someone who will replace him | The member of the departing member will replace him |
| 8 | Development | The application doesn't handle with the load. | 3 | 2 | 6 | We estimated with the client the load that should be on the application and consulted with the practitioner about the appropriate work platform | consulted with the practitioner again about the appropriate work platform. |
| 9 | Development | Lack of knowledge in software so that we can't implement features. | 3 | 1 | 3 | By design and understanding all parts of the system in depth we understood which issues we need to deal with and we consult with people with experience in the field. | Reading online materials and consultations with experienced people. |
| 10 | Development | Unfamiliarity with the development environment. | 3 | 1 | 3 | By design and understanding all parts of the system in depth we understood which issues we need to deal with and we consult with people with experience in the field. | Reading online materials and consultations with experienced people. |

The main risk in our project is compliance with client requirements. Our client has specific and well defined requirements. He knew what he wanted from the beginning and he expects us to stand in them.
we will handle with this risk by a deeper and tighter surveillance.
The foundations' prototype we built made us understand the parts of the system that we have to deal with in order to qualify. Charts help us understand wich classes we will need and which platforms we will use.
The statecharts help us to disassemble the requirements for details and we will confront them with the client in order to get to the depth of his wishes.


#### Security

אין איזכור לא למחוק בנתיים

### Initial Test Plan (optional)

### Wireframes