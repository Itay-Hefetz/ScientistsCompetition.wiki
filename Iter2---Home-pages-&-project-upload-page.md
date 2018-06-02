## Iteration 2 - Home pages & project upload page

## Table of contents
* [Iteration Goals](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter2---Home-pages-&-project-upload-page#goals)
* [Team Roles](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter2---Home-pages-&-project-upload-page#team-roles)
* [Task Management](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter2---Home-pages-&-project-upload-page#task-management)
* [Total Estimation](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter2---Home-pages-&-project-upload-page#total-estimation)
* [Screen Shots](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter2---Home-pages-&-project-upload-page#screen-shots)
* [Diagrams](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter2---Home-pages-&-project-upload-page#diagrams)
* [Code review](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter2---Home-pages-&-project-upload-page#code-review)
* [Code tests](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter2---Home-pages-&-project-upload-page#code-tests)
* [Meeting Summaries](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter2---Home-pages-&-project-upload-page#meeting-summaries)
* [Retrospective](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter2---Home-pages-&-project-upload-page#retrospective)
* [Client Feedback](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter2---Home-pages-&-project-upload-page#client-feedback)
* [Deployment](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter2---Home-pages-&-project-upload-page#deployment)
* [Next Iteration Planning](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter2---Home-pages-&-project-upload-page#next-iteration-planning)

## Goals
**In this iteration we are planning to create student and teacher home pages, project upload page and secure all pages so that only registered users (according to their permissions) can view the pages**

* [creating student/teacher home page](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/9)
  * Allow teacher to add a recommendation (US15).
  * Allow teacher to view & update his students projects. (US17).
  * Allow student to view & update his details
* [creating project upload page](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/10)
  * Allow student to upload a project file (US7).
  * Store project file and data in database.

* [Security](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/29)
  * Protect pages, so only allowed users can observe pages.

**Remark: You can view our US(User stories) in our SRS document**

## Team Roles
In this iteration we have divided the work in the following order:

**Adi Halali** - Responsible for the graphical design of the nav bar, users home-page, contact-us page and messages page.
   
**Moran Zargari** - Responsible for the graphical design of the project-upload page and for the development of the user messages system. Also responsible for security

**Itay Hefetz** - Responsible for all user input data collection and validation and logic of the pages that were developed in this iteration. Also responsible for making the connection between teacher/student and user/project.

**Alex Levenzon** - Responsible for all database back-end operations that were needed in order to store/read data from the database tables. features includes uploading files, downloading files, storing information in database tables and receiving it back to the user.

**Igor Kholodenko** - Responsible for QA manual testing and for writing this document.


## Task Management
### Issues and boards
The current tasks, and their matching iterations and priority can be found in the [issues page](https://github.com/Itay-Hefetz/ScientistsCompetition/issues)

The main project Kanban board can be found [here](https://github.com/Itay-Hefetz/ScientistsCompetition/projects/4)

### Total Estimation
In this iteration our time estimations were correct and we managed to complete almost all of our tasks on time. We have some more work to do in the teacher home-page screen and adding extra features to the project update page. Most of the time took for learning the development environment and competing with a-sync functions that were new to us.
### Screen Shots
Before iteration:
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/before-iter2.JPG?raw=true)

After Iteration:
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/after-iter2.JPG?raw=true
)

## Documentation
### Diagrams
Relevant diagrams to all development iterations can be found at the [SDS document](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/SDS#uml-modeling)
### Code review
Code review is shared across team members both verbally and through group e-mail. Also, all of our team members are responsible to document their written code after each commit that they made. Product files are divided into corresponding folders , each folder contains different feature or product service - with its corresponding files.

### Code tests
1) Update Personal Data:
   In this option the user can change is name and surename must be in Hebrew, phone number must be correct and Gender.


before: ![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/testFiles/%D7%A2%D7%93%D7%9B%D7%95%D7%9F_%D7%A4%D7%A8%D7%98%D7%99%D7%9D_%D7%9C%D7%A4%D7%A0%D7%99.png)

After: 
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/testFiles/%D7%A2%D7%93%D7%9B%D7%95%D7%9F_%D7%A4%D7%A8%D7%98%D7%99%D7%9D_%D7%90%D7%97%D7%A8%D7%99.png)

Error: 
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/testFiles/%D7%A2%D7%93%D7%9B%D7%95%D7%9F_%D7%A4%D7%A8%D7%98%D7%99%D7%9D_%D7%98%D7%A2%D7%95%D7%99%D7%95%D7%AA%20%D7%91%D7%9E%D7%99%D7%9C%D7%95%D7%99.png)

2) Upload New Project:
   Here you can register new project for the contest, the description of the project and upload file.

  First stage- filling the project details-
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/testFiles/%D7%91%D7%93%D7%99%D7%A7%D7%94_1.png)
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/testFiles/%D7%91%D7%93%D7%99%D7%A7%D7%94%202.png)
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/testFiles/%D7%91%D7%93%D7%99%D7%A7%D7%943.png)

3) View Uploaded project:
   Here you can see the detailes of the project that was submited to the contest.

![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/testFiles/%D7%A4%D7%A8%D7%98%D7%99_%D7%91%D7%93%D7%99%D7%A7%D7%94.png)

### Meeting Summaries
The customer was updates twice during the iteration about the current development status of the project. His feedback was positive and we will held a meeting on next Wednesday to discuss some topics that we need to get close on and to review the work we did until now.

## Retrospective
In this iteration the development process was a little bit more complicated for us and took significantly more time. We managed to finish almost all of our tasks with a delay of one day. Some small features in this iteration still have to be improved. Overall this iteration was really challenging but we think that we coped with the challenges on our best side. 

### Strengths in this iteration
Working as a team, most of the time together, proved itself really well in all aspects and saved us a lot of time not deal with issues that related to under knowledge. If somebody got stuck - one of our team members gave him an extra hand.
Also, coping with bugs and fixing then as a team was really useful to our development experience and to the progress of the project 

### Inertia weaknesses
Dealing with asynchronous functions was the real issue in this iteration. It took us a lot of time and nerves to understand how to work with functions that doesn't depend on the PC computation time but on the internet transfer speed too. 
### Lessons from the lecture or practice
Understanding how to work in the correct way with GIT and how to write small tests to check our application was really helpful for us in this iteration. 

### Web-app screen shots with the available and functional web-pages
![](https://github.com/Itay-Hefetz/ScientistsCompetition/raw/master/Documents/iter2c.JPG?raw=true)
![](https://github.com/Itay-Hefetz/ScientistsCompetition/raw/master/Documents/iter2b.JPG?raw=true)
![](https://github.com/Itay-Hefetz/ScientistsCompetition/raw/master/Documents/iter2.JPG?raw=true)
![](https://github.com/Itay-Hefetz/ScientistsCompetition/raw/master/Documents/iter2a.JPG?raw=true)
## Client Feedback
Client will give his full feedback for this iteration at the meeting that we will held on this Wednesday.

## Deployment
Our current alpha deployment is up and running at [this link](https://scientistscompetitionv1.firebaseapp.com/loginScreen).

Currently this version supports functional features:
* Full user registration
* Login/Logout and password reset option
* Home page with navigation through all available application pages
* Change registration details
* Upload project including user file (This is still under development for full features).
* View and update project details (This is still under development for full features).

The application has this under development screens

* Checkers home page
* Managers home page

## Next Iteration Planning
The third iteration planning can be found [here](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter3--Checker-&-Manager-home-pages)
