# SDS - Software Design Specification

## Table of content
1. [Introduction Document Goals](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/SDS#introduction-document-goals)
2. [Main Goals](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/SDS#main-goals)
3. [Main Product Features & Capabilities](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/SDS#main-product-features--capabilities)
4. [Related Documentation](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/SDS#related-documentation)
5. [UML Modeling](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/SDS#uml-modeling)
   * [Class Diagram](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/SDS#class-diagrams)  
   * [CRC Cards](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/SDS#crc-cards) 
   * [State Charts Diagrams](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/SDS/#state-chart-diagrams)
   * [Sequence Diagrams](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/SDS/#sequence-diagrams)  
   * [Deployment Diagram](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/SDS#deployment-diagrams)
6. [Persistence.](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/SDS#persistence)
7. [Non-functional Requirements.](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/SDS#non-functional-requirements)

## Introduction Document Goals

This document will describe the architecture and design  of the project Web application. Will show the structure of the various classes and provide several views of the system design to facilitate communication and understanding of the system.
He intends to capture and pass on the significant architectural and design decisions made for this project.

## Main Goals
1. Planning the system correctly and efficiently.
2. Preparing an orderly structure so that we can write a clean code divided into organized structures.
3. To set an anchor for the readiness of our functional application.
4. Check the correctness of the structure.

## Main Product Features & Capabilities

| # |      Main Capabillty      | Capability Description | Risks Levels |
|---|-----------------| ---------- | ----------|
| 1 | Register to the system | Students need to be able to register to the system for submitting theit work | High |
| 2 | Uploading projects | The student that was signed-up should be able to upload is project | Medium |
| 3 | Destribute projects that was submited by students |  The manager should be able to devide the work between the checker by the fiels of the project | Medium |
| 4 | Teacher recommendation upload file | The guiding teacher can be able to upload a recommendation for the project that he responsible for | Medium |
| 5 | Giving review for the projects | The checker can add his review for the project without the students see it | Medium |
| 6 | Managing Competition | The manager can open/close/edit competition | High |
| 7 | Creating Users | The manager create  user for checkers | Low |
| 8 | Exporting Data into Excel Sheets | The manager can export all of the data in the competition (Name/Projects/Reviws) | Low |
| 9 | Login to the System | Any registered user will be able to login by email and password to his main page| High |
| 10 | Sending status e-mails | The system will send auto emails for users to describe their project submission status. Admin can send his own e-mails too| Medium|

## Related Documentation

   * [Risk Management](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/inception#risk-management)

## UML Modeling
### Class Diagram
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/Class%20Diagram.jpeg)

### CRC Cards
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/CRC%20Chart.jpeg)

### State Chart Diagrams
#### Checker State Chart Diagram
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/State%20Chart%20Checker.png)
#### Manager State Chart Diagram
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/State%20Chart%20Manager.png)
#### Student & Teacher State Chart Diagram
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/State%20Chart%20Student%20%26%20Teacher.png)


### Sequence Diagrams
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/Manager%20Sequence%20diagram.jpeg)
\
\
\
\
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/Student%20Sequence%20Diagram.jpeg)

### Deployment Diagram
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/Deployment%20chart.png)
## Persistence 
 *	The application's data including registered users, student projects, project files, teacher recommendations and 
 checkers review will be stored in a Google’s Firebase database service.
 *	The Web-app will send/receive data automatically with the database.
 *	User authentication will be maintained by the Firebase authentication system.
## Non-functional Requirements
1.	security - The information stored in the database server will be encrypted via Firebase service. Only registered users, will get access to the application data, and perform I/O operations, according to their permissions.                              

2.	maintainability – Users with Admin/Master permissions can manage all registration system settings, including:

       *	Users management.
       *	Competitions management.
       *	Export all available information.

3.	usability - The application will be designed in a user-friendly format that include:
       *	modern designed web pages. 
       *	registration progress-bar.
       *	Generating mail messages with project status. 
       *	clear instructions for registration at each step.
       *	For managers – simple but useful management tools.