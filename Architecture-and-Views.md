Architectural Representation

This document presents the architecture as a series of views; use case view, logical view, process view, deployment view and implementation view.  These are views on an underlying Unified Modeling Language (UML) model. This document also describes the data view, performance and quality views of the system.

## 2.1 Logical View 
Audience: Designers, Programmers, Testing staff
Area: Functional requirements, system layers
	Describes the design of object model

## 2.2 Process View 
Audience: Programmers
Area: Non-functional requirements, describes the design’s concurrency and synchronization aspects.

## 2.3 Deployment View
Audience: DB administrators, system engineers, deployment managers
Area: Persistence- describes architecturally significant persistent elements in the data model. Describes the mapping of the software onto the hardware and shows the system’s distributed aspects. 

## 2.4 Implementation View
Audience: Programmers, code testers
Area: software components, describes the modules and subsystem divisions of the system.

# 6. Architectural Goals and Constraints
There are some key requirements and system constraints that have a significant bearing on the architecture. They are:

## 6.1 Server side
ESS (Exam Scheduling System) will be hosted on a web server. Since this is a web based application, the underlying client OS can be any computer operating system (Linux, MAC, Windows). Apache will be used as the central database server. All communication with client has to comply with public HHPS, TCP/IP communication protocol standards. 

## 6.2 Client side
Users will be able to access ESS only online. Initially, this will be hosted as a standalone application but may later be integrated with other university systems.Clients/users are expected to use a modern web browser such as Mozilla Firefox 10, Internet Explorer 9, Google Chrome, or Safari to get full user experience. 

## 6.3 Persistence
All the data will be saved in the central server. This is a relational database that implements the 3rd normal form (Apache).

## ## 6.4 Reliability/Availability
The system will be subjected to several continuous testing (unit testing, integration testing, system testing) before being deployed to make sure that the system is reliable. These tests will be implemented at every phase of development.  The Apache server can respond to many clients at the same time while maintaining data integrity. 

## 6.5 Performance
The system responds to any request under standard database and web server timeouts (30 seconds). The system performance also depends on available hardware, network and internet connection capabilities. Tasks like the timetable generation on hundreds of courses may take comparatively high time. Therefore, actual performance can only be determined after the system is deployed and tested. 

## 6.6 Development tools
The project incorporates many development tools.
* Programming: Python (Jupyter notebook), React.js and Express.js (middleware)
* Database: MySQL
* Diagrams: draw.io
* Database connection: MySQL connector
* Schedule: taiga.io

Use Case Diagram:
![](/home/katofgondor/Desktop/UseCaseDiagram.png)

The actor, in this case will be the administrator at the Exams and Graduations Office. The actor will invoke the following use cases: 

Upload csv file- to upload the courses.csv and students.csv files
Select courses- which allows the actor to choose which courses to schedule
Update clash parameter- changes the current clash parameter to the new parameter entered by the actor

Update sessions- change the max number of exam sessions to the one specified by the actor
Create timetable- this is the actual generation of the optimised timetable
Read timetable- this displays the generated timetable
Update timetable- generates a new timetable after parameters have been changed then it invokes Read timetable to display the updated timetable
Read course session- invokes Read timetable to find the course in the generated timetable then it displays the session details for that course
Read course interactions- invokes Read timetable to find all the courses that interact with the specified course in the generated timetable then it displays all the related courses
Read worst timetable- invokes Read timetable to find the student with the worst timetable and display the worst timetable

# 8. Logical (Class) View 

This is a description of the logical view of the architecture. It describes the most important classes, their organization in service packages and subsystems, and the organization of these subsystems into layers. It also describes the most important use-case realizations, for example, the dynamic aspects of the architecture. A class diagram is included to illustrate the relationships between architecturally significant classes, subsystems, packages and layers.

## 8.1 Layering

The ESS is divided into 3 layers. The layering model of the ESS application is based on associating each layer with a particular responsibility. This model was chosen because it separates various system responsibilities from one another so as to improve system development, reusability and maintenance. 




