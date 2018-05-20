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
### Main Goals
**In this iteration we are planning to create student and teacher home pages and project upload/view page, and secure all pages so that only registered users (according to their permissions) can view those pages**

* [creating student/teacher home page](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/9)
  * Allow teacher to add a recommendation (US15).
  * Allow teacher to view & update his students projects. (US17).
  * Allow student to view & update his details
* [creating project upload page](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/10)
  * Allow student to upload a project file (US7).
  * Store project file and data in database.

* [Security](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/29)
  * Protect pages, so only allowed users can observe pages.

* 
**Remark: You can view our US(User stories) in our SRS document**

## Team Roles
In this iteration we divided the work in the following order:

**Adi Halali** - Responsible for the graphical design of the nav bar, users home-page, contact-us page and messages page. 
   
**Moran Zargari** - Responsible for the graphical design of the project-upload page and for the development of the user 
                    messages system.

**Itay Hefetz** - Responsible for all user input data collection and validation and logic of the pages that were developed 
                  in this iteration. Also responsible for making the connection between teacher/user and user/project

**Alex Levenzon** - Responsible for all database back-end operations that were needed in order to store/read data from the 
                    database tables. features includes uploading files, downloading files, storing information in database 
                    tables and receiving it back to the user. 

**Igor Kholodenko** - Responsible for QA manual testing and for writing this document. 


## Task Management
### Issues and boards
The current tasks, and their matching iterations and priority can be found in the [issues page](https://github.com/Itay-Hefetz/ScientistsCompetition/issues)

The main project Kanban board can be found [here](https://github.com/Itay-Hefetz/ScientistsCompetition/projects/4)

### Total Estimation
In this iteration our time estimations were correct and we managed to complete all of our tasks on time and even before time. Most of the time for learning the development environment.
### Screen Shots
Before iteration:
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/before-iter2.JPG?raw=true)

After Iteration:

## Documentation
### Diagrams
Relevant diagrams to all development iterations can be found at the [SDS document](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/SDS#uml-modeling)
### Code review

### Code tests

### Meeting Summaries
The customer was updates twice during the iteration about the current development status of the project.
His feedback was positive and we will held a meeting on next Wednesday to discuss some topics that we need to get close on and to review the work we did until now. 

## Retrospective


### Strengths in this iteration


### Inertia weaknesses


### Lessons from the lecture or practice


### Web-app screen shots with the available and functional web-pages
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/iter2b.JPG?raw=true)
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/iter2.JPG?raw=true)
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/iter2c.JPG?raw=true)
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/iter2a.JPG?raw=true)
## Client Feedback
Client will give his full feedback for this iteration at the meeting that we will held on this Wednesday. 

## Deployment
Our current alpha deployment is up and running at [this link](https://scientistscompetitionv1.firebaseapp.com/loginScreen)

Currently this version supports functional features:
* Full user registration 
* Login/Logout and password reset option
* Home page with navigation through all available application pages 
* Change registration details
* Upload project including user file (This is still under development for full features)
* View and update project details (This is still under development for full features)

The application has this under development screens
* Contact us
* Messages

## Next Iteration Planning
The third iteration planning can be found [here](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter3--Checker-&-Manager-home-pages)
