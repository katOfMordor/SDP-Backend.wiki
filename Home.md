# SDP Backend Wiki
### The backend of a exam-scheduling system

![](https://www.google.com/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&cad=rja&uact=8&ved=2ahUKEwjA_IT2lYbdAhUD66QKHZg3DcQQjRx6BAgBEAU&url=http%3A%2F%2Fchittagongit.com%2Ficon%2Fvector-calendar-icon-27.html&psig=AOvVaw2S4DkF4NbjTroQgnW321GO&ust=1535216656540987)

In large tertiary institutions ,scheduling can be a cumbersome task. The large number of students, courses and the sheer diversity characteristic of cosmopolitan institutions can make the task of scheduling exams a bit more than trivial. The difficulty of this task, traditionally done manually by a team of tireless employees in the 'examination board', is worsened by amongst other factors:cross faculty students and practical limitations on the number of exam sessions available, venues, the existence of religious and public holidays and the like.

This problem can be solved to a large extent by a well known computer science algorithm called Graph Colouring. With vertices of the graph represented by Courses and the weight of the edges between them being the number of students two courses share, the graph colouring algorithm aims to provide a colour to each vertex such that no two adjacent vertices have the same colour. 

This project is largely split into two sections,the front end and the back end.
 
The Back-end is responsible for the more computationally expensive processes of the project, processes that the user is largely oblivious of. This includes all processes involved in the colouring of the graph.This will be done with two input files.

1.  A registration File that lists a student by ID and all the courses each student is registered for
2. A courses file that provides a list of all the courses offered by the university and their respective exams.

At a high level the backend will,in end,be able to perform the following tasks:

* Process,clean and validate file data 
* Colour the graph with the least possible number of colours
* Generate different graphs based on the limitation on the number of sessions in the exam period
* Generate different graphs based on the parameter(number of students) that define a clash
* Generate different graphics based on different colouring schemes

### Technology
The algorithms ins this sections are programmed in python wit jupyter-notebook and express.js for the middleware





