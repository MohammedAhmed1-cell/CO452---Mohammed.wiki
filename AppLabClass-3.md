# App03: Student Grades
## Description
The purpose of this application is to calculate the final grade for a student who has completed four modules when enrolled on a particular course
## Features
* Create **Student** with a name, id, and credits for completed modules (each Module is 30 credits)
* Create **Course** with a code, title and final mark
* Create **Module** with a code, title and mark (a mark is an integer value between 0 and 100)
* Enrol **Student** on a **Course**
* Add four **Module**s to a **Course**
* print the modules in a course
* Award a mark to a **Student** for a **Module**
* Calculate a final mark for a **Student** completing the **Course** (the mean mark of four Modules)
* Calculate a final grade for a **Student** completing the **Course** (Grades A,B,C,D and F)

| Grade | Min Mark |
| :---: | :---: |
| A | 70 |
| B | 60 |
| C | 50 |
| D | 40 |
| F | 0 |
## Design
![App03-Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App03-classes.jpg)   

A simple version of this application can be created without using an **ArrayList** and without using repetition or loops following the 
[Kiss Principle](https://medium.com/@devisha.singh/the-kiss-principle-in-software-development-everything-you-need-to-know-dd8ea6e46bcd) 
These are the focus of Chapter 4.

Careful thought is needed to establish which class should be responsible for which feature and how to communicate between the classes.

See [Single Responsibility Principle](https://reflectoring.io/single-responsibility-principle/)

![*Class Diagram to be inserted by the student1*]()

### Additional Java Concepts
YOU CAN GET A FIRST CLASS MARK (80%) FOR FUNCTIONALITY WITHOUT USING THE CONCEPTS BELOW IN App03.
1. Using and ArrayList to store the four Modules
2. Using an enumeration for grades
3. Using loops to access the four modules

## Testing
*To be completed by the student*
## Evaluation
*To be completed by the student*
