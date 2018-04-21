# Iteration 0 - Zero Feature Release

## Table of content
1. [Iteration Goals](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/iter0-zfr#iteration-goals)
2. [Team Roles](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/iter0-zfr#team-roles)
3. [User Stories](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/iter0-zfr#user-stories)
4. [Task Management](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/iter0-zfr#task-management)
   * [links to issues and boards](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/iter0-zfr#links-to-issues-and-boards)
6. [Prototype](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/iter0-zfr#prototype)
7. [Documentation](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/iter0-zfr#documentation)
8. [Meeting Summaries](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/iter0-zfr#meeting-summaries)
9. [Retrospective](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/iter0-zfr#retrospective)
10. [Process, Methods & Tools](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/iter0-zfr#process-methods--tools)
11. [Next Iteration Planning](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/iter0-zfr#next-iteration-planning)


## Iteration Goals
The 'ScientistsCompetition' project will be developed by the Agile method and will include a few rounds.
The ZFR (Zero Feature Release), the first iteration, will focuse on the administrative organization and infrastructure without product supply. 
The ZFR contains:

1. List of User Stories that are sorted by the customer needs and divided by rounds.
2. Exploring the necessary development tools: 
   * Present prototype current state.
   * start using Angular2 and Firebase. 
   * Start using the version control system.
3. The first iteration will be designed using the Scrum method.

## Team Roles
We believe that all our team members should contribute to the project in all aspects. so because
of that, there will be no specific roles for team members. Every team mate will do everything and in each
iteration we will change roles.

## User Stories
   * **US1** - Student will be able to register to the system.
   * **US2** - Student will be able to login into the system.
   * **US3** - Teacher will be able to register to the system.
   * **US4** - Teacher will be able to login into the system.
   * **US5** - Checker will be able to login into the system.
   * **US6** - Manager will be able to login into the system.
   * **US7** - Student will be able to upload a project file.
   * **US8** - Manager will be able to create new users.
   * **US9** - Manager will be able to view and update projects.
   * **US10** - Manager will be able to view Students details.
   * **US11** - Manager will be able to assigned projects to the Checkers.
   * **US12** - Manager will be able to send messages to the users.
   * **US13** - Manager will be able to export data.
   * **US14** - Manager will be able to view and update competitions.
   * **US15** - Teacher will be able to add recommendation.
   * **US16** - Checker will be able to add project feedback.
   * **US17** - Teacher will be able to view & update his students projects. 
 
## Task Management
### Iteration 1 - Student/Teacher registration & Login:
   * US1, US3: Student/Teacher registration page - **allow Student/Teacher to register**.          
   * US2, US4: Student/Teacher validate the data was received through Firebase- **Store user registration data in database**.
   * US1-US6: Create Login page and allow login with registered users - **validation through Firebase**.

### Iteration 2 - Student/Teacher home page & project upload page:
   * US7, US15, US17: creating Student/Teacher home page.
   * US7: creating project upload page - **store project file and data in database**.

### Iteration 3 - Checker home page & Manager home page and tools:
   * US5, US16 - First Part: creating Checker home page. 
   * US6, US8-US14: creating Manager home page.
   * US8: allow the Manager to create new users.
   * US11 - First part: connecting Checker to projects.

### Iteration 4 - Manager tools:
   * US14: view & update Projects and competitions - **only registered users**.
   * US12: sending project status message.
   * US11 - Second Part, US16 - Second Part: Checkers management.  
   * US13: data export- **Excel files**.
   
### links to [issues](https://github.com/Itay-Hefetz/ScientistsCompetition/issues) and [Kanban Board](https://github.com/Itay-Hefetz/ScientistsCompetition/projects/4)

### Total Estimation
Each iteration estimation is set in each [milestone](https://github.com/Itay-Hefetz/ScientistsCompetition/milestones)

## Prototype
   We updated the [prototype](https://proto-d8703.firebaseapp.com/#/screens/d12245cc-1680-458d-89dd-4f0d7fb22724) according to clients feedback. For now it includes all systems screen excluding only the specific screens of management page
 
## Documentation
   * [Main task board](https://github.com/Itay-Hefetz/ScientistsCompetition/projects/4)
   * [Issues](https://github.com/Itay-Hefetz/ScientistsCompetition/issues)
   * [User manual](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/User-Manual)
   * [SRS](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/SRS)

## Meeting Summaries
Each meeting summary and reviews can be found in the respective iteration documentation page on the wiki starting from the first iteration.

## Retrospective
Retrospective information will be relevant from the first iteration forward

## Process, Methods & Tools
* Visual Studio Code
* Firebase Database
* angular

## [Next Iteration Planning](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter1-MVP)
The first iteration planning can be found [here](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter1-MVP)
### Iteration 1 - Student/Teacher registration & Login:
   * US1, US3: Student/Teacher registration page - **allow Student/Teacher to register**.          
   * US2, US4: Student/Teacher validate the data was received through Firebase- **Store user registration data in database**.
   * US1-US6: Create Login page and allow login with registered users - **validation through Firebase**.