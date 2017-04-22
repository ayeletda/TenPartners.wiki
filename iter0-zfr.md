# Iteration 0 - Zero Feature Release


צרפו קישור להפצת אב-הטיפוס שלכם. בשלב זה ההפציה יכולה להיות מסך פשוט עם מידע ראשוני על הפרויקט, אך מומלץ להתחיל לבדוק טכנולוגיות נוספות נדרשות. במידת הצורך פרטו בעמוד ה-ZFR את תכולות אב הטיפוס.


The application's screens:

1. login

2. "home page"- the DB- all the projects (for searching or adding comments about old projects)

3. settings

4. adding a project (a form)

5. board- pulled projects

6. projects for voting (with status and chat)

7. my projects (the user's own projects)

The prototype includes some of the screens.

Here are some links to them:

קישור להפצת אב טיפוס להוסיף בסוגריים

 ▫️  [Home page]()

 ▫️  [Login page](https://tenpartners-3d1e8.firebaseapp.com/)


## Iteration Goals
<ol>
<li>List the User Stories sorted by customer needs and divided by rounds</li>
<li>Display our Prototype - the App screens view</li>
<li>Getting started with version management</li>
<li>Preliminary documentation</li>
<li>Planning the first round using the Scram method</li>
</ol>

## Team Roles
Scrum Master : Adva

Product Owner :Ayelet

## Task Management
### Iteration1:
Finish the app screens

Add the Functionality of:
<ul>
<li>US1.Web user Authentication - the login page </li>
<li>US2.Viewing other people suggestions</li>
<li>US3.Viewing stuff suggestions</li>
<li>US4.Viewing past projects in "TenPartners"</li>
<li>US5.Adding option to Fill out a project proposal form</li>
</ul>

### Iteration2:
Add the Functionality of:
<ul>
<li>US6.The project management</li>
<li>US7.Chat discussion about a project</li>
<li>US8.Voting for the project</li>
<li>US10.Get project time alert</li>
</ul>

### Iteration3:
<ul>
<li>US11.Deleting a project after two weeks</li>
<li>US12.Deleting an unselected project</li>
<li>US13.Viewing projects I own</li>
<li>US14.Adding to the administrator option to change the cost of the project</li>
<li>US15.Adding to the administrator option to change the date of the project</li>
<li>US16.Adding to the administrator option to delete a project</li>
</ul>

### Iteration4:
In the next iteration we will do Testing to the software




#### links to [issues](../../issues) and [boards](../../projects)

#### Total Estimation

#### Screen shots

Project Management Board - Iter0 - start:
![](https://github.com/Avia-Cheriker/pics-for-homworks/blob/master/project%20managment%20bord%20-%20FZ0%20-%20begin.PNG)

## Documentation
Relevant docs. diagrams

## Meeting Summaries

## Retrospective

### Process, Methods & Tools

## Next [[Iter1-MVP-XXX]] Planning

In the next iteration we will Finish the app screens
and add the Functionality of:
<ul>
<li>US1.Web user Authentication - the login page </li>
<li>US2.Viewing other people suggestions</li>
<li>US3.Viewing stuff suggestions</li>
<li>US4.Viewing past projects in "TenPartners"</li>
<li>US5.Adding option to Fill out a project proposal form</li>
</ul>

Test scenarios: 


| # | User-Story | Test description | Expected result |
|---|------------|---------------------------------------------------------------|-------------------------------------|
| 1 |Web user Authentication.|Login with valid user information.|Login to the system.|
| 2 |Web user Authentication.|Login with invalid user information.| An error message appears on the screen due to the entry invalid user information.| 
| 3 |Viewing other people suggestions.| Clicking the appropriate button for viewing suggestions that offered by other people.|Appropriate suggestions are displayed to the user (The corresponding screen is displayed).|
| 4 |Viewing stuff suggestions.|Clicking the appropriate button for viewing suggestions that offered by people from the stuff.|Appropriate suggestions are displayed to the user (The corresponding screen is displayed).|
| 5 |Viewing past projects in "TenPartners".|Clicking the appropriate button for viewing past projects in "TenPartners".| Appropriate projects are displayed to the user (The corresponding screen is displayed).|
| 6 |Adding option to Fill out a project proposal form.| Clicking the appropriate button for filling out a project.|The appropriate form for filling out an offer appears.|
| 7 |Adding option to Fill out a project proposal form.|Filling in the form with valid details.|Sending the form successfully to the organization.|
| 8 |Adding option to Fill out a project proposal form.|Filling in the form with invalid details|An error message appears on the screen due to the entry invalid user information.|
| 9 |The project management.|Clicking the appropriate button which makes it possible to take responsibility for a project.|The project is removed from the general proposal list, it appears in the list of projects that I own and in the list of projects that are candidates for selection.|
|10|Chat discussion about a project.|Sending messages from 2 different users|Messages appear in each user's chat.|
|11|Chat discussion about a project.|When there are messages in chat, we will disconnect from the app and reconnect.|The messages still appear.|
|12|Voting for the project.|Clicking the appropriate button for voting for the project.|The number of clicks for the project increases by one.|
|12|Voting for the project.|Clicking the appropriate button for voting against the project.|The number of clicks against  the project increases by one.|
|13|Get project time alert.|Adjusts the clock on the computer to suitable times when an alarm should appears.|An alert appears.|
|14|Deleting a project after two weeks.|Adjusts the clock on the computer two weeks after the project was brought up for discussion.|The project has been deleted from the proposed projects.|
|15|Deleting an unselected project.|Adjusts the clock on the computer two weeks after the project was brought up for discussion.|The project has been deleted from the list of projects that are eligible for a vote.|
|16|Viewing projects I own.|Clicking the appropriate button for viewing project I own.|Appropriate projects are displayed to the user (The corresponding screen is displayed).|
|17|Adding to the administrator option to change the cost of the project.| Going to the list of projects I own and clicking the appropriate button for changing the cost of project.|A field to enter the new price appears.|
|18|Adding to the administrator option to change the date of the projec.|Going to the list of projects I own and clicking the appropriate button for changing the date of project.|A field to enter the new date appears.|
|19|Adding to the administrator option to delete a project.|Going to the list of projects I own and clicking the appropriate button for deleting project.|The project no more appears in the list of projecs I own.|


