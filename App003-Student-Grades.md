# App03: Student Grades
## Description
The applications is used to calculate the final mark and grade for a student who has completed four modules as part of their course.  To complete a module the students must be awarded a mark of 40% or more.

In this first version of the App you can assume that their will only ever be four modules, and no final grade can calculated unless the student has completed four modules.  

You can use an ArrayList to store 4 modules if you understand that concept, or you can simple have four attributes in a Course, one for each of the modules.

## Requirements
The application must have the following features
1. It can create a Student object.
2. It can create a Course object.
3. A student can be enrolled on a course.
4. It can create a Module with a title, a module code and a percentage mark.
5. A percentage mark can be awarded to a module
5. A course must contain four modules.
6. Module details can be printed.
7. Four modules can be added to a course.
8. The details of the course and its modules can be printed
9. A final grade can be calculated for a course consisting of 4 modules.
10. The final grade and the marks for the four modules can be printed out for a student

Marks are always whole numbers and they can be converted into grades using the following conversion table:-
* Marks 0 - 39   = F
* Marks 40 - 49  = D
* Marks 50 - 59  = C
* Marks 60 - 69  = B
* Marks 70 - 100 = A
## Design
![Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App03-classes.jpg)
## Testing
* 1. Student student1 = new Student("Jakub", "15076");

* 1. Course course1 = new Course("computing", "g4100");

* 1. Module module1 = new Module("programing", "co452", 50);

* 1. Module module2 = new Module("Web", "co453", 60);

* 1. Module module3 = new Module("AI", "co454", 50);

* 1. Module module4 = new Module("database", "co455", 50);

* 1. course1.addamodule(module1);

* 1. course1.addamodule2(module2);

* 1. course1.addamodule3(module3);

* 1. course1.addamodule4(module4);

* 1. course1.calculatefinalmark();

* 1. C

* 1. course1.print();

* 1. Course Name:computing Course Code:g4100

* 1. Name of the moudle: programing Code of the moudleco452 Mark:50

* 1. Name of the moudle: Web Code of the moudleco453 Mark:60

* 1. Name of the moudle: AI Code of the moudleco454 Mark:50

* 1. Name of the moudle: database Code of the moudleco455 Mark:50

