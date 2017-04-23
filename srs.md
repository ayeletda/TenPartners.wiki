# SRS - Software Requirements Specification 📁 

## Project Information

🔹 Name: TenPartners

🔹 Team:

 ▫️  Adva Avraham-Cahana

 ▫️  Avia Cheriker

 ▫️  Ayelet Daniel

 ▫️  Hadas Ben Mordechai

 ▫️  Racheli Elias



## Table of Contents

[**Introduction**](https://github.com/ayeletda/TenPartners/wiki/srs#introduction)

:point_right: [Goal](https://github.com/ayeletda/TenPartners/wiki/srs#goal)

:point_right: [Scope](https://github.com/ayeletda/TenPartners/wiki/srs#scope)

:point_right: [Glossary](https://github.com/ayeletda/TenPartners/wiki/srs#glossary)

:point_right: [Overview](https://github.com/ayeletda/TenPartners/wiki/srs#overview)

[**Use cases**](https://github.com/ayeletda/TenPartners/wiki/srs#use-cases)

:point_right: [Actor & Stakeholer Table](https://github.com/ayeletda/TenPartners/wiki/srs#actor--stakeholer-table)

:point_right: [Main Use-case Diagram](https://github.com/ayeletda/TenPartners/wiki/srs#main-use-case-diagram)

:point_right: [UC1](https://github.com/ayeletda/TenPartners/wiki/srs#uc1)

:point_right: [UC2](https://github.com/ayeletda/TenPartners/wiki/srs#uc2)

[**User Stories**](https://github.com/ayeletda/TenPartners/wiki/srs#user-stories)

[**Environmental Requirements**](https://github.com/ayeletda/TenPartners/wiki/srs#environmental-requirements)

:point_right: [Software Requirements](https://github.com/ayeletda/TenPartners/wiki/srs#software-requirements)

:point_right: [Hardware Requirements](https://github.com/ayeletda/TenPartners/wiki/srs#hardware-requirements)

:point_right: [Additional Requirements](https://github.com/ayeletda/TenPartners/wiki/srs#additional-requirements)

:point_right: [Other / Non-functioanl Requirements](https://github.com/ayeletda/TenPartners/wiki/srs#other--non-functioanl-requirements)

:point_right: [User Interface Prototype](https://github.com/ayeletda/TenPartners/wiki/srs#user-interface-prototype)

[**The client review**](https://github.com/ayeletda/TenPartners/wiki/srs#the-client-review)



## Introduction


Tenpartners, winner of the 2011 Jewish Futures Competition, is a non-profit
platform that enables young Jews to collaborate and create great Jewish
experiences for their local Jewish communities. We make Jewish community
service more grass-roots, collaborative and accessible to a new generation of lay
leaders. Members of a TEN partnership fund equal, small one-time donations
into a local bank account that they manage, and then evaluate and vote on
program proposals using our custom-built and easy-to- use collaboration platform.
Members take turns (voluntarily) taking responsibility for a specific project. The
TEN partnership system fosters creativity, involvement, collaboration and
leadership without demanding large amounts of time or money or in-person
meetings.
A TEN partnership&#39;s programs must be financially sustainable - they must be
designed to recoup their underwritten cost, so that the partnership stays
“evergreen” without needing further funding.
The dinosaur/institution model of Jewish communal organizations is by and large
not attracting our next generation of communal lay leaders. Tenpartners&#39; unique
technology platform and communal action business model enables or addresses
many of the major hot-button issues facing the Jewish communal world today.

### Goal
Our product is a web application developed for TenPartners (client) and will be used by groups of 10 people who wish to contribute money to the Jewish community and influence the usage of their contribution. The application will allow each group to upload, discuss, and vote on ideas for community projects. The source of the proposals is the TenPartners general database, suggestions from the field and suggestions from participants in the groups themselves. The project is designed to make it easier for members of the group to avoid the need to meet face-to-face in reality, thereby enabling people who do not have time.
The project will serve as a fertile ground platform for receiving ideas for community projects and raising them for discussion and deciding whether to accept them.

Supported operations by the product:

1 Access product content only for authorized users.

2 Getting ideas. (Also requires access to the TenPartners repository and access to people's suggestions).

3 Suggesting ideas.

4 Discussion of different ideas. (This is possible only after one of the group members took responsibility of the project).

5 Decision time is two weeks per project.

6 Voting on the idea project will be accepted if has seven or more out of ten votes. 

We note that the product does not constitute a platform for the division of roles in the execution of the community projects themselves and does not deal with their implementation, but rather constitutes a platform for selecting the various projects.
The product has many advantages, at the micro level - it will allow, for example, saving time for donors, accessibility, concentration of all ideas in one place, separate discussions for each project, and at the macro level will encourage other people to contribute because they will feel influential and capable. And thus the Jewish community will benefit more.

### Scope

The system will be a web application that is based on a client-server model.

Client-side: sending requests to the server.

Server-side: managing the database.

The database will contain the projects' information votes and comments and the users' information.

The application will be used in all over the world, so it will be only in English.

Limits of the system:

1. In each TenPartnerShip there will be only 10 members.

2. The user will not be able to earase any detail in the application.

Software: We are going to use Angular 2 as the platform for building the web applications.

There are planned to be 10 users in each TenPartnership, and at least 10 TenPartnerships (in the begining).

Hardware: The project doesn't refer to any hardware component.

Significant reliability and performance:

* There has to be a secured login, so we will use a google authentication.

* There will be 2 levels of permission: _admin_ who can approve a project submission, change the number of approval votes etc. and _member_ who can nominate a project, vote for and against and comment on it.


### Glossary

**Master Database** – the main database of all historical suggested Projects for all tenpartnerships.

**The “Board”** – Projects that have been suggested to your tenpartnership and are awaiting nomination by one of the tenpartners in order to move to Vote.

**Voting in Progress** – Projects that have been nominated by one of the tenpartners and are now subject to Vote.

**Announcements** – announcements and updates from the Admin.


### Overview

The document will contain:
* Use Cases, that will describe grafically possible situations.
* User Stories, that will detail the requirements and describe them better.
* Environmental Requirements.

## Use cases

### Actor & Stakeholer Table

|The actor name        |Goals    
| ------------- |:-------------:| 
|The organization's database  |<ol><li>Preserves various ideas for projects they have previously done by TenPartners (not necessarily the specific district) that users can access.</li><li>Check whether the incoming user has permission to view the product content.  </li></ol>  | 
| DB of the main branch     | Keeps different ideas for projects uploaded from different people to all TenPartners groups or pre-designated for the specific district.      |  
| Group of 10 people (10 Partners) |<ol><li> The Users. </li><li>Accessing the product content using Log-in.</li><li>Raise the various ideas for discussion. </li> <li>Discussing different ideas.</li><li> Deciding whether to choose an idea or not. </li> </ol>   | 
|Others | Raise different ideas for community projects for all TenPartners or for a specific district.|
|The organization itself (TenPartners)|<ol><li></li>The Customers.<li>Provide passwords and permissions for different users. </li></ol>
|The Jewish community | The Jewish community will benefit from the projects and the results of the selection.|

### Main Use-case Diagram

![use case](https://github.com/Avia-Cheriker/Applications-use-cases/blob/master/TENPartners%20use-case%20EN.png)

### UC1

Raising a project proposal for discussion:
One of the main actions for which the application was intended is to raise a project proposal for discussion, and we will therefore analyze it in depth.


|Name of the scenario       | UC1. Raising a project proposal for discussion  |  
| ------------- |:-------------:| 
|Leading actor  |One of the group members (one of 10 Partners) | 
|Goal | Raising a project proposal for discussion |
|Scope and level | The User |
|Stakeholders and interests | Proposes - to bring to the discussion an idea that wants to be implemented.The rest of the TenPartners - will discuss all the raised ideas they have taken responsibility for. The organization itself (TenPartners) - the more people will contribute the more projects will be executed.The Jewish community in the same district - participates and enjoys the chosen projects.|
|Description | Once a member of the group sees a proposal for a project that interests him and wants to implement it, he raises the proposal for discussion (must at least one member of the group take responsibility for its implementation first) The number of proposals discussed in a certain period is limited (about 5 suggestions).|
|Trigger|One of the group members has a proposal for a project that he wants to implement.|
|Prerequisite |<ol> <li>One of the members of the group passed the login screen.</li><li> One of the group members took responsibility for the project.</li></ol>|
|Successful termination conditions | The proposal was raised for discussion. |
|Termination failure conditions | The proposal was not discussed.|
|A major success scenario | <ol><li>The system displays a home screen where there are suggestions for projects that you can choose to upload for discussion, search option, and selection of search database.</li><li>One of the group members chooses one of the projects</li><li>The system displays the information about the project and allows it to choose whether to upload it for discussion.</li><li>He chooses to bring the project up for discussion and remains waiting for one of the members of the group (including himself) to take responsibility for the project.</li><li>If one of the staff members is responsible for the project, the project will be discussed.</li></lo>|
|Extensions (Errors)|<ol><li><ul><li>The problem: None of the staff members take responsibility for the project and the time allotted for it is therefore not raised for discussion.</li><li>Possible treatment: This problem will not be dealt with because some of the preconditions for raising a project is taking responsibility for it in order to prevent the fall of selected projects between the cracks.</li></ul></li><li><ul><li> The problem: An Internet connection problem caused the upload to fail</li><li>Possible treatment: We will issue an error message in the event of such a malfunction in order to notify the uploader of the problem and thus allow him to try to upload it again.</li></ul></li></ol>|
|Alternative scenarios|<ol><li> One of the people in the group is looking for a proposal for a project according to a particular topic that he chooses to upload.</li><li> One of the members of the group chooses to raise the project proposal on a particular date rather than at the same time.</li></ol>

[link](https://en.wikipedia.org/wiki/Use_case#Design_scopes)

### UC2

Vote for uploaded project:
A second major action for which the application was intended is a vote for the project that was brought up for discussion, and we will analyze it further.

|Name of the scenario       | UC2. Voting for uploaded project.  |  
| ------------- |:-------------:| 
|Leading actor  |One of the group members (one of 10 Partners) | 
|Goal | Selection of a project presented by a member of the team. |
|Scope and level | The User |
|Stakeholders and interests | TenPartners members - The amount of project choices affects the execution of a project.The organization itself (TenPartbers) - the goal of the organization is that as many projects as possible are executed so that this goal is achieved by selected projects.Jewish community in the same district - participates and enjoys the chosen projects.|
|Description | Once a project proposal is submitted for discussion, it is allotted about two weeks to be elected. Each member of the team can decide whether or not to vote for the implementation of the project. Once a majority of 7/10 people have chosen to put the project into practice, the project is chosen. If two weeks have passed and we have not reached a majority of 7/10 votes, the project proposal is rejected and deleted from the list of proposed projects.|
|Trigger| Some projects are waiting for approval and there is an unexploited budget.|
|Prerequisite |<ol> <li>One of the members of the group passed the login screen.</li><li> One of the group members took responsibility for the project.</li><li> One of the members of the group suggested that the project be brought up for discussion.</li></ol>|
|Successful termination conditions | A member of the group managed to vote for the project he wanted. |
|Termination failure conditions | The group member was unable to vote for the project despite his wishes.|
|A major success scenario | <ol><li>The system displays a screen in which there are proposals for projects that have been raised for discussion.</li><li>A member of the group votes for one of the projects he wanted.</li><li>The number of votes for the project is updated</li><li> If the number of votes reached 7/10 the project was chosen.</li></ol>|
|Extensions (Errors)|<ol><li><ul><li>The problem: The allotted time for a vote for the project ended before the member of the group managed to vote for him even though he wanted to.</li><li>Possible treatment: This problem will not be addressed because some of the functionality required of the system is to allocate time to vote to prevent a large number of unwanted proposed projects.</li></ul></li><li><ul><li> The problem: An Internet connection problem caused the vote to fail.</li><li>Possible treatment:We will issue an error message in the event of such an error in order to inform the pointer of the problem and thus allow it to try to point again.</li></ul></li></ol>|
|Alternative scenarios|One member of the group chooses to vote against the project.|

[link](https://en.wikipedia.org/wiki/Use_case#Design_scopes)

## User Stories

|       | The story |  Description
| ------------- | ------------- |:-------------:| 
|US1|Web user authentication |As one of the ten members we need to have the ability to connect to the system by using a user name and password and to have the ability to use the "Remember me" option in order to keep our user in the app so we will sign in again in an easier way.|
|US2|Viewing other people suggestions |As one of the ten members of the group I want to view other people suggestions for projects so that I can choose if I want to take responsibility for it.|
|US3|Viewing stuff suggestions |As one of the ten members of the group I want to view stuff suggestions projects so that I can choose if I want to take responsibility for it.|
|US4|Viewing past projects in "TenPartners" |As one of the ten members of the group I want to view past projects so that I can choose if I want to take responsibility for it.|
|US5|Filling out a project proposal form|As one of the ten members that want to propose idea for a new project I would like to suggest it in the application in a way that one of the ten members of the group will be able to decide if to manage it or not.|
|US6|The project management|As one of the ten members of the group I want to suggest some project in a way that I will be in charge on the project if the project will selected.|
|US7|Chat discussion about a project|As one of the ten members I want to have the ability to write and read in a chat about a specific project.|
|US8|Voting for a project|As one of the ten members of the group I want to get permission to vote for or against a project so that I can influence the decision whether to execute the project or not.|
|US9|Project time alert|As the main administrator I would like the members of "TenPartners" to be warned if they have not yet voted so they will rush to vote before the project will be deleted.|
|US10|Deleting a project after a specified time|As the main administrator I would like that the project that spent two weeks in the system without anyone taking responsibility for it will be deleted so that new projects will be discussed and projects that are not relevant will not take up any unnecessary space.|
|US11|Deleting an unselected project| As the main administrator I would like that project that not have being choosen by more than 6 members will be deleted so that new projects will be discussed and projects that are not relevant will not take up any unnecessary spaceor.|
|US12|Viewing projects I own| As one of the ten members of the group I want to see projects which I took responsibility for to manage them effectively|
|US13|Changing the cost of the project|As the main administrator I would like to be able to change the cost of the projects which I own so that I will be able to Raise or lower the price based on additional contributors or increase cost consumption for the specific project|
|US14|Changing the date of the project |As the main administrator I would like to be able to change the date of the projects which I own so that I can change the date if there was a problem on the previous date|
|US15|Deleting a project by the owners|As the main administrator I would like to be able to delete projects which I own so that if someone has offered an inappropriate project I will can delete it.|


## Environmental Requirements
### Software Requirements

1. The system will be convenient and easy for the user.
2. The system will allow a team member tenPartners to connect as an administrator.
3. The system will allow the 10 team members of a group to connect to the specific group.
4. The system will implement a page of chat to each 10 group members.


We are going to use Angular 2 as a platform for building the web applications.

There are planned to be 10 users in each TenPartnership, and at least 10 TenPartnerships (in the begining). 

### Hardware Requirements

We do not have hardware requirements.

### Additional Requirements

1. We will use Google's encryption in order to achieve security; the user will be able to login using his Facebook/ LinkedIn/ Google user.
2. System design based on the requirements of "TenPartners" manager.
3. Storage and maintenance data for projects managed by the organization.
4. The ideal database should be big, dynamic and quick enough even if it grows significantly. We will start from a small database and the organization will provide his ideal database if wants it.
5. Any user with login permissions can view all the projects and basic information of his crew.
6. Any user with login permissions can edit the details of the projects for which he took responsibility.

### Other / Non-functioanl Requirements

#### Non-functioanl requirements:

▫️ The application will be easy to use for the user.

▫️ The design will be minimalistic.

#### Contradictory or unclear requirements, that will be fixed after a meeting with the client:

▫️ The user will be able to add a comment on a project that was executed in his TenPartnership- where? in the app, on the website?

▫️ The projects can be pulled to the board from the DB. How? in what format will it be? what are the parameters in a form?

▫️ The user will get notifications while a project is on the board too many days. How many days? what kind of notification?

▫️ When a user becomes a leader of a project:

- Will he be able to regret?

- What might happen if he will?

- Will the project get back to the board?

▫️ What is the scope of the DB? How many TenPartnerships are going to use the application?

### User Interface Prototype

**Login page:**

![](http://www.interload.co.il/upload/1329339.png)

**page afrer login**

![](http://www.interload.co.il/upload/4642196.png)

**voting projects page**

![](http://www.interload.co.il/upload/4518762.png)


[app code](https://github.com/ayeletda/TenPartners/tree/master/TenPartnersApp)


## The client review

"Just a few notes/questions on what i saw:
- Authotization/login - will t only be using Google Auth or will there be other options (Facebook, LinkedIn, email/password)?
- Maybe I don’t see these in the github spec but some functions that i think are important that we discussed:
- The user who “nominated” (takes responsibility for) a project get’s a type of “admin” status for that project, whereby he/she gets the ability to set the a) budget b) participation price c) date for the project as it goes to vote
- Some process for filtering / checking projects before they go onto the database - what did we decide about this in our meeting? Do we screen projects? Always? Only if they are suggested by outsiders / nonmembers?
- A process for creating a new TenPartnership, for adding/removing individual members

In general it looks great to me-
Let me know if there are other open issues or things we need to decide on to move forward."
