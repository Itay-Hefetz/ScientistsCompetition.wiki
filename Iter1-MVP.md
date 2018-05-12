## Iteration 1 - Minimum viable product

## Table of contents
* [Iteration Goals](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter1-MVP#iteration-goals)
* [Team Roles](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter1-MVP#team-roles)
* [Task Management](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter1-MVP#task-management)
* [Total Estimation](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter1-MVP#total-estimation)
* [Screen Shots](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter1-MVP#screen-shots)
* [Diagrams](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter1-MVP#diagrams)
* [Code review](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter1-MVP#code-review)
* [Meeting Summaries](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter1-MVP#meeting-summaries)
* [Documentation](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter1-MVP#documentation)
* [Retrospective](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter1-MVP#retrospective)
* [Client Feedback](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter1-MVP#client-feedback)
* [Deployment](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter1-MVP#deployment)
* [Next Iteration Planning](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter1-MVP#next-iteration-planning)

## Goals
### Main Goals
**In this iteration we are planning to allow student/teacher registration and login verification**
   * [Create user registration web page](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/6)
      * Allow student registration to the system (US1)
      * Allow teacher registration to the system (US3)
   * [Connect to fireBase DB and store provided form data there](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/7)
      * Store students registration data in database. (US2)
      * Store Teachers registration data in database (US4)
   * [Create Login web page and allow authentication through Firebase server](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/8)
      * Validation through Firebase (US1-US6)
### Sub goals
* Learn how to code in angular using the Visual Studio Code IDE
* Prepare the working repository through Git and Github and create synced folders on each of developers computers
* Learn how to integrate and work with Firebase Database

**Remark: You can view our US(User stories) in our SRS document**
## Team Roles
In this iteration we divided the work in the following order:

**Adi Halali** - Responsible for the design of the web pages that were included in this iteration. 
Tools that were used through the development process: HTML tags, CSS and BootStrap.
   
**Moran Zargari** - Responsible for authentication development that includes secure login to the website using the Firabase authentication tools. 

**Itay Hefetz** - Responsible for the registration form validation process including validation logic and error messages that correspond the specific input error.

**Alex Levenzon** - Responsible for website connection to Firebase DB - Allowing to store/read registered users information in/from the database

**Igor Kholodenko** - Responsible for webpage routing and writing the iteration wiki page.   


## Task Management
### Issues and boards
The current tasks, and their matching iterations and priority can be found in the [issues page](https://github.com/Itay-Hefetz/ScientistsCompetition/issues)

The main project Kanban board can be found [here](https://github.com/Itay-Hefetz/ScientistsCompetition/projects/4)

### Total Estimation
In this iteration our time estimations were correct and we managed to complete all of our tasks on time and even before time. Most of the time for learning the development environment.
### Screen Shots
Before iteration:
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/before-Iter1.jpg?raw=true)
After Iteration:
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/after-Iter1.jpg?raw=true)

## Documentation
### Diagrams
Relevant diagrams to all development iterations can be found at the [SDS document](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/SDS#uml-modeling)
### Code review
Code review is shared across team members both verbally and through group e-mail. Also, all of our team members are responsible to document their written code after each commit that they made. Product files are divided into corresponding folders , each folder contains different feature or product service - with its corresponding files.
### Code tests
During all of the development process in this iteration, each function and feature that was written and added to the code has passed all the relevant checks that are relevant for its functionality, including:
* Input tests - Validate form validation tests
* Output tests - Messages popup when they should and displaying the relevant informantion
* DB function tests - write, read and update data from firebase. We checked that all the DB functions are working well

Tests were made by our team members - each test was held by a team member that didn't write the checked code - in order to check as much as more failure cases.
### Meeting Summaries
In this iteration we managed the connection with the customer through phone and e-mail.
From our talks we understood that till now he is very satisfied from the work that we have done.
We asked him to make a meeting in order to understand his requirements for the management tools (not held in this iteration).
At the last day of this iteration we will notify the customer with a link to the current deployment of our product in this iteration.
## Retrospective
The project progress is well beyond initial planning and the tasks were finished within the given timeframe, so in retrospective there are no comments to be made. Everything worked just fine for us and we managed to complete all of our tasks on the best side that we could for this iteration.

### Strengths in this iteration
Working as a team, most of the time together, proved itself really well in all aspects and saved us a lot of time not deal with issues that related to under knowledge. If somebody got stuck - one of our team members gave him an extra hand  

### Inertia weaknesses
Learning the development language and understanding the Database fundamentals took us some time - that could be saved if we were able to develop in an environment that we are already familiar with. 

### Lessons from the lecture or practice
The materials of the lecture and the practice were useful: From practice we took the firebase connection fundamentals and from the lecture - the idea of GIT source control.

### Web-app screen shots with the available and functional web-pages
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/loginScreen.JPG?raw=true)
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/RegistrationScreen.JPG?raw=true)
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/PasswordReset.JPG?raw=true)
## Client Feedback
We've contacted the client and sent him a link to the current deployment of the application. We are currently waiting for his written feedback and we will add it here as soon as we will get it.
## Deployment
Our current alpha deployment is up and running at [this link](https://scientistscompetitionv1.firebaseapp.com/loginScreen)

Currently this version supports full user registration, login and password reset option.
At the home page (after login) there is an inner test tool that will be relevant in the next iteration
## Next Iteration Planning
The second iteration planning can be found [here](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter2---Home-pages-&-project-upload-page)
     