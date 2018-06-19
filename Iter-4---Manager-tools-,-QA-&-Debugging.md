## Iteration 4 - Manager Tools

## Table of contents
* [Iteration Goals](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter-4---Manager-tools#goals)
* [Team Roles](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter-4---Manager-tools#team-roles)
* [Task Management](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter-4---Manager-tools#task-management)
* [Total Estimation](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter-4---Manager-tools#total-estimation)
* [Screen Shots](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter-4---Manager-tools#screen-shots)
* [Diagrams](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter-4---Manager-tools#diagrams)
* [Code review](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter-4---Manager-tools#code-review)
* [Code tests](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter-4---Manager-tools#code-tests)
* [Meeting Summaries](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter-4---Manager-tools#meeting-summaries)
* [Retrospective](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter-4---Manager-tools#retrospective)
* [Client Feedback](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter-4---Manager-tools#client-feedback)
* [Deployment](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter-4---Manager-tools#deployment)

## project summary

- [Delivery](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter-4---Manager-tool#delivery)
- [Lessons and conclusions](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter-4---Manager-toollessons-and-conclusions)
  - [Project-wide retrospective](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter-4---Manager-tool#project-wide-retrospective)
  - [Work process](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter-4---Manager-tool#work-process)
- [Testing](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter-4---Manager-tool#testing)
- [Team values perspective](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Iter-4---Manager-tool#team-values-perspective)

## Goals
**In this iteration we are planning to build the management pages and implement the management tools**

* [creating Manager home page](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/12)
  * Allow manager to login into the system (US6).
  * Allow manager to create new users (US8).
  * Allow manager to view and update competitions (US14).
  * developing manager tools.

* [create new users](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/13)
  * Allow the Manager to create new users (US8).

* [view & update competitions](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/15)
  * view & update Projects and competitions - only registered users (US14).

* [Checkers management](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/17)
  * Checkers management (US11, US16).

* [data export- Excel files](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/17)
  * data export- Excel files (US13).

* [project status](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/16)
  * sending project status message (US12).

* [Security](https://github.com/Itay-Hefetz/ScientistsCompetition/issues/29)
  * Protect pages, so only allowed users can observe pages.

**Remark: You can view our US(User stories) in our SRS document**


## Team Roles
In this iteration we have divided the work in the following order:

**Adi Halali** - Responsible for all application pages design and nav-bar operation handings, especially at managers page 

**Moran Zargari**- Responsible for the development of all the tables in the web-app the display information and allowing 
                   different operations to managers, checkers and teachers

**Itay Hefetz** - Responsible for messages system development, adapting web-forms for different users and making 
                  validation requirements. Also wrote the Wiki

**Alex Levenzon**- Responsible for messages system development. competition settings developments, excel export 
                   development, some more service tools and form fixes. Also wrote the Wiki
 
**Igor Kholodenko**- Responsible for QA. Also wrote the Wiki

## Task Management
### Issues and boards
The current tasks, and their matching iterations and priority can be found in the [issues page](https://github.com/Itay-Hefetz/ScientistsCompetition/issues)

The main project Kanban board can be found [here](https://github.com/Itay-Hefetz/ScientistsCompetition/projects/4)


### Total Estimation
In this iteration our time estimations were correct and we managed to finish all of our development tasks on time. This is mainly because of that we started the work on managers page at the third iteration. 
On the last few days we got some feedback from the client with some requirements to change some features that were developed. Although the requirements were received in the last minute, we managed to complete them to.

### Screen Shots
Before iteration:
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/after-iter3.JPG?raw=true)

After Iteration:

![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/after-iter4.JPG?raw=true)


## Documentation
### Diagrams
Relevant diagrams to all development iterations can be found at the [SDS document](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/SDS#uml-modeling)
### Code review
Code review is shared across team members both verbally and through group e-mail. Also, all of our team members are responsible to document their written code after each commit that they made. Product files are divided into corresponding folders, each folder contains different feature or product service - with its corresponding files.

### Code tests
Manager Project List in the current Competition
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/project-list.png?raw=true)

Exporting all Info to Excel
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/%D7%99%D7%A6%D7%99%D7%A8%D7%AA%20%D7%98%D7%91%D7%9C%D7%AA%20%D7%90%D7%A7%D7%A1%D7%9C.PNG?raw=true)

Publishing Result
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/%D7%A4%D7%A8%D7%A1%D7%95%D7%9D%20%D7%AA%D7%95%D7%A6%D7%90%D7%95%D7%AA.PNG?raw=true)

Creating & Updating all Kind of Users
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/%D7%99%D7%A6%D7%99%D7%A8%D7%AA%20%D7%9E%D7%A9%D7%AA%D7%9E%D7%A9%D7%99%D7%9D.png?raw=true)

### Meeting Summaries
Almost all of our development process is held during our weekly 2-3 days meeting at our college. Working as a team is a great idea and has a lot of advantages. 
During our development meetings we discuss our tasks, divide them, plan the work and of course - implementing the features of this iteration.
Especially in the last iteration we met more then before and also worked together on the phone

## Retrospective
In this final iteration, the development process was quiet challenging and took from us much more time and effort then any other iterations. We managed to finish all of our tasks on time, before the final presentation that will be held on this week. We managed to complete all of our development issues that were opened, and made them, for our thoughts, on the best side.

### Strengths in this iteration
Working as a team, most of the time together, proved itself really well in all aspects and saved us a lot of time not deal with issues that related to under knowledge. If somebody got stuck - one of our team members gave him an extra hand. Also, coping with bugs and fixing then as a team was really useful to our development experience and to the progress of the project. In this iteration we understood what does it mean to cope with clients last minute wishes and negative/positive feedback. On the bottom line, we answered well to all client requests, both verbally or in a way of developing the feature that he asked.

### Inertia weaknesses
Because of the pressure from the end of the semester, it was really hard for us to concentrate on the project and to stay cool with the final minute client requests. 

### Lessons from the lecture or practice
Actually in this iteration we took some parts of knowledge that we gained through all of the semester lectures. 
Each lesson gave us a point of thinking or an idea for how to finish the project on the best side

### Web-app screen shots with the available and functional web-pages
Useres list and manager toolbar
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/iter4a.jpg?raw=true)
Send messages to different groups of users, including individual messages
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/iter4b.jpg?raw=true)
The list of projects in the competition, including advanced management options
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/iter4c.JPG?raw=true)
Viewing messages, including the option to reply to a message and delete messages
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/iter4e.JPG?raw=true)
Open/ close competition. 
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/iter4f.JPG?raw=true)
Projects table
![](https://github.com/Itay-Hefetz/ScientistsCompetition/blob/master/Documents/iter4g.JPG?raw=true)

## Client Feedback
During this iteration we held a meeting and phone discussions with the customer. We presented him our current deployment of the website and asked some final questions about the features that we developed and will be developed, that were not so clear to us. The customer was really impressed from what we did so far. The customer gave us some comments about things that he wanted to change and also told us how the last development features should be and what they should include.
As for our thoughts, the client is really impressed with the web-site and will definitely use it! 


## Deployment
Final version of our web-app can be found [here]
(https://scientistscompetition.firebaseapp.com)
All client requirements are done.

# Project summary

### Delivery

The product will be delivered in two forms:
1. The actual product will be delivered as an Web site that can be found at this [Address](https://scientistscompetition.firebaseapp.com).
2. The code and comprehensive documentation will be delivered through our GitHub repository

## Lessons and conclusions

### Project-wide retrospective
During the development process that was done through the semester, we got to conclusion in some points:

1. Problem solving and finding solutions to problems that were popped during the development process is better to solve 
   inside the development team - and not to relay on solutions that are given by the course team. Its better for us as 
   junior engineers to solve problems by ourselves 
2. Feature development limitations should always be presented to the client at the beginning of each iterations. Sometimes 
   for the client some development feature sounds like a work of two seconds - but for the developers it could take much 
   longer time.
3. Documentation is important only to a point at which no one will need it. The project documents should always be concise 
   and accurate to the nature of their purpose.

Overall, the project development went very well for us and communications both inside the team and with the client were good. The code was written with high standards and the product was delivered on time with all and even extra features. 
As for some improvements - it would be nice if the course team will be more involved in clients requests - not all requests are severe for this kind of project and course.
Challenges were encountered in the form of coping with completely new to us development language(Angular 2) and external services integration, such as Firebase. but all challenges were consequentially resolved. The [risk management table](https://github.com/Itay-Hefetz/ScientistsCompetition/wiki/Inception#risk-management) was accurate from the beginning and due to the risks being thought for the difficulties made by them it was easier to handle with. Work with the client was very productive and each meeting led to major improvements in the product. 

### Security 
Security in our web-app was reflected by securing our web-app with authentication system - only registered and authenticated users can login into the system. Also, security took part by creating different web pages for different user types. Admin's home page is only for admin, also at teachers and checkers. For example, only admin can access his home page and student can't access web-pages that are connected to checker/teacher/manager. 
From the side of data encryption - data that is stored in our system is encrypted by Firebase database and passwords are stored only in the Google authentication module. 
Our client made it clear that personal users information isn't considered sensitive in this web-app.

### Work process

Work process through the project was done in Agile. each iteration held 2 weeks and a meeting with the client was held at the end of almost each iteration. Commits were done to master branch to avoid big merges across the team and because of that some extreme programming principles were applied in the way of continuous integrations and frequent commits. This work process was perfect for the team in the way that it both set a boundary for features development time and gave us a feedback from the client every two weeks.

### Testing
Through all of our development process(During all 4 iterations), testings were inseparable part of the development process. Each team member was responsible during each iteration to test his development functions/pages and was responsible to check the whole system functions. If one found a bug - he immediately updated other team members and wrote it down in a "bug list" that we managed in Google Docs. This method was really useful for us and it was really comfortable during the development process.
At the end of the last iteration we set down for a day of QA and last bug fixes in order to give as much as complete and working product to the client.  

### Team values perspective
During all of the development process we tried to maintain strong team connections and communications. 
Those were reflected by

* Working together as a team in the college's conference room once or twice a week
* Daily team updates proved them selves very helpful do the development process
* Analyzing each iteration process as a team and taking the good points and learning from the bad - for the next iteration

Also during the iterations development - if we had some disagreements on some topic - we managed to close all the gaps between us in a polite and quick way.

### Project-wide retrospective
* implementaion - From the beginning of the semester we knew that this project won't be just a regular development task.
                  We knew that we are going to learn the development language(Angular 2) and the environment (VS code, 
                  Firebase) completely through the development process. It was not a simple challenge at all but we think 
                  that we coped with it very well. This course gave us a real opportunity to feel from close how industry 
                  looks like - when you have to compete with new challenges on pressure everyday and for that we are 
                  thankful to the course team. 

* Requirements - Dealing with clients requirements thought us some important things too. Requirements were written down 
                 already in the SRS page after meeting with the client but through all of the development process they 
                 changed, and those changes were not so simple to implement. The most important lesson from this part was 
                 to create some boundaries that we will not pass and from the other side - to be more in contact with the 
                 client in order to catch changes as fast as it possible.

* Testings - We can say that this point, from our view, has to be discussed at the early beginning of the semester and has to include explanations on how to write automation tests for our project. We feel that if we were using this knowledge from the beginning of the development - and were writing automation tests - the development process could be much easier for us.  