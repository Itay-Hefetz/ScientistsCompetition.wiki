## Iteration 3 - Checker & Manager home pages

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

* [creating Checker home page](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/11)
  * Allow checker to login into the system (US5).
  * Allow checker to add project feedback (US16 ).
* [connecting Checker to projects](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/14)
  * Connecting Checker to projects (US11 ).
* [creating Manager home page](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/12)
  * Allow manager to login into the system (US6).
  * Allow manager to create new users (US8).
  * Allow manager to view and update competitions (US14).
  * Start developing manager tools.

* [Security](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/29)
  * Protect pages, so only allowed users can observe pages.

**Remark: You can view our US(User stories) in our SRS document**

## Team Roles
In this iteration we have divided the work in the following order:

**Adi Halali** - Responsible for the UI design of the new developed pages. also responsible for alerts for new messages

**Moran Zargari** - Responsible for creating generic table list view that we will use at the projects view page from the
                    side of the teacher/checker/manager. Although responsible for security

**Itay Hefetz** -  Responsible for the improvement of project upload/update pages and users home pages. Also 
                   responsible for the creation of basic checker/manager home pages and responsible for handling repair 
                   and upgrades according to customer requirements.

**Alex Levenzon** -  Responsible for the improvement of project upload/update pages and users home pages. Also 
                     responsible for the creation of basic checker/manager home pages. Responsible for writing the wiki 
                     iteration page.

**Igor Kholodenko** - Responsible for the development of clock feature that will block users from sending or changing 
                      projects after a given period of time. Also made the QA tests.


## Task Management
### Issues and boards
The current tasks, and their matching iterations and priority can be found in the [issues page](https://github.com/Itay-Hefetz/ScientistsCompetition/issues)

The main project Kanban board can be found [here](https://github.com/Itay-Hefetz/ScientistsCompetition/projects/4)

### Total Estimation
In this iteration our time estimations were not so correct and because of that we left some issues under development, especially the managers home page that we hope that we will finish in the upcoming days. . Most of the time took for learning the development environment and competing injecting dynamic html and js code through jquery in angular - that were new to us.
### Screen Shots
Before iteration:
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/after-iter2.JPG?raw=true)

After Iteration:
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/after-iter3.JPG?raw=true)

## Documentation
### Diagrams
Relevant diagrams to all development iterations can be found at the [SDS document](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/SDS#uml-modeling)
### Code review
Code review is shared across team members both verbally and through group e-mail. Also, all of our team members are responsible to document their written code after each commit that they made. Product files are divided into corresponding folders , each folder contains different feature or product service - with its corresponding files.

### Code tests
* login as checker
![login as checker](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/testFiles/check3a.JPG?raw=true)
* Notice of a lack of details based on the status stored in Firebase
![Notice of a lack of details based on the status stored in Firebase](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/testFiles/check3b.JPG?raw=true)
* Link a teacher to related student projects
![Link a teacher to related student projects](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/testFiles/check3c.jpg?raw=true)
* Sending a message by admin
![Sending a message by admin](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/testFiles/check3d.JPG?raw=true)
* Receiving the message on the student's message screen
![Receiving the message on the student's message screen](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/testFiles/check3e.JPG?raw=true)
* validation tests
![validation tests](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/testFiles/check3f.JPG?raw=true)
### Meeting Summaries
Almost all of our development process is held during our weekly 2-3 days meeting at our college. Working as a team is a great idea and has a lot of advantages. 
During our development meetings we discuss our tasks, divide them, plan the work and of course - implementing the features of this iteration.
## Retrospective
In this iteration the development process was complicated for us and took significantly more time that the second iteration. We managed to finish about 80% of our tasks with a delay of two days. Some features in this iteration still have to be improved and developed. 
Overall this iteration was really challenging but we think that we coped with the challenges on our best side.

### Strengths in this iteration
Working as a team, most of the time together, proved itself really well in all aspects and saved us a lot of time not deal with issues that related to under knowledge. If somebody got stuck - one of our team members gave him an extra hand. Also, coping with bugs and fixing then as a team was really useful to our development experience and to the progress of the project.
Worse to mention - during the iterations we learned how to use search engines really well - now we can find answers to questions that we have much faster that before - because of the experience that we gained from this course

### Inertia weaknesses
Completing our tasks on time was the big issue in this iteration. Although the features were not so hard to develop - they are full of small features and parts that we had to develop and check that they all work together well.

### Lessons from the lecture or practice
Understanding how to work in the correct way with TDD and how to write small tests to check our application was really helpful for us in this iteration.

### Web-app screen shots with the available and functional web-pages
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/iter3a.JPG?raw=true)
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/iter3b.JPG?raw=true)
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/iter3c.JPG?raw=true)
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/iter3d.JPG?raw=true)


## Client Feedback
During this iteration we held a meeting with the customer. We presented to him our current deployment of the website and asked some questions about the features that we developed and will be developed, that were not so clear to us. The customer was really impressed from what we did so far. She gave us some comments about things that she wanted to change and also told us how the feature development should be like and what it should include. You can find the bullet point of the meeting summary here: [link]

## Deployment
Our current alpha deployment is up and running at [this link](https://scientistscompetitionv1.firebaseapp.com/loginScreen).

Currently this version supports functional features:
* Full user registration
* Login/Logout and password reset option
* Home page with navigation through all available application pages
* Change registration details
* Upload project including user file (This is still under development for full features).
* View and update project details (This is still under development for full features).
* View and update projects in a list view for teacher
* Upload recommendations through checkers home page
* Make some basic management tasks through managers home page

Pages that are still under development:
* Checkers home page
* Managers home page

## Next Iteration Planning
The fourth iteration planning can be found [here](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter-4---Manager-tools)
