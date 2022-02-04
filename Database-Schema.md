
### Table of Contents
1. Database Structure
2. Connection to DB

***
## Database Structure
Tables | Attributes 
--- | --- 
Users | studentID, firstname, lastname, department, email, password, gender, course, url, nationality, profile, specialization
Faculty| facultyname, facultyID, departmentID, courseID, info
Departments| departmentname, departmentID
CourseTaken| coursetakenID, userID, review, courseID
Course| coursename, facultyID, departmentID, courseID
Chat| userID, connectedID
Comments| userID, CommentsID, PostID, description
Posts| userID, PostID, description

## UML Representation of AllyGators.
UML![UML Allygators](https://github.com/kovurusaisachin/AllyGator/blob/main/Frontend/allygator_frontend/UML%20Diagram%20db.png)

