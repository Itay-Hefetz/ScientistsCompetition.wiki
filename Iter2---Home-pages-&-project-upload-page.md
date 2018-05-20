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
**In this iteration we are planning to create student and teacher home pages, creating project upload page, and secure all pages so that only registered users (according to their permissions) can view the pages**

* [creating student/teacher home page](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/9)
  * Allow teacher to add a recommendation (US15).
  * Allow teacher to view & update his students projects. (US17).
  * Allow student to view & update his details
* [creating project upload page](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/10)
  * Allow student to upload a project file (US7).
  * Store project file and data in database.

* [Security](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/29)
  * Protect pages, so only allowed users can observe pages.

### Sub goals
* 
**Remark: You can view our US(User stories) in our SRS document**

## Team Roles
In this iteration we divided the work in the following order:

**Adi Halali** - 
   
**Moran Zargari** - 

**Itay Hefetz** - 

**Alex Levenzon** - 

**Igor Kholodenko** -   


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
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/after-iter2.JPG?raw=true
)

## Documentation
### Diagrams
Relevant diagrams to all development iterations can be found at the [SDS document](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/SDS#uml-modeling)
### Code review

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

## Retrospective


### Strengths in this iteration


### Inertia weaknesses


### Lessons from the lecture or practice


### Web-app screen shots with the available and functional web-pages

## Client Feedback

## Deployment

## Next Iteration Planning
The third iteration planning can be found [here](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter3--Checker-&-Manager-home-pages)
