# Allygator-API collection

These are the collection of APIs that are available

<!--- If we have only one group/collection, then no need for the "ungrouped" heading -->



## Endpoints

* [User-API](#user-api)
    1. [GET USERS LIST](#1-get-users-list)
        * [GET USERS LIST](#i-example-request-get-users-list)
    1. [GET USERS WITH DEPT NAME](#2-get-users-with-dept-name)
        * [GET USERS WITH DEPT NAME](#i-example-request-get-users-with-dept-name)
    1. [GET USERS BY EMAIL](#3-get-users-by-email)
        * [Valid Email](#i-example-request-valid-email)
        * [Invalid Email](#ii-example-request-invalid-email)
    1. [GET USER BY ID](#4-get-user-by-id)
        * [Valid-Student-ID](#i-example-request-valid-student-id)
        * [Invalid-Student-ID](#ii-example-request-invalid-student-id)
    1. [REGISTER (ADD USERS)](#5-register-add-users)
        * [Unique-Mail-ID](#i-example-request-unique-mail-id)
        * [EMPTY-DATA](#ii-example-request-empty-data)
        * [Existing-Email](#iii-example-request-existing-email)
    1. [Update User](#6-update-user)
        * [Unique-Mail-ID](#i-example-request-unique-mail-id-1)
        * [Existing-Email](#ii-example-request-existing-email)
        * [Invalid-Student-ID](#iii-example-request-invalid-student-id)
        * [Empty-Data](#iv-example-request-empty-data)
    1. [Delete user](#7-delete-user)
        * [Valid-Student-ID](#i-example-request-valid-student-id-1)
        * [Invalid-Student-ID](#ii-example-request-invalid-student-id-1)
    1. [Login](#8-login)
        * [Valid-Credentials](#i-example-request-valid-credentials)
        * [Invalid-Credentials](#ii-example-request-invalid-credentials)
* [Department-API](#department-api)
    1. [GET DEPARTMENT LIST](#1-get-department-list)
        * [GET DEPARTMENT LIST](#i-example-request-get-department-list)
    1. [GET DEPARTMENT BY ID](#2-get-department-by-id)
        * [Valid-Department-ID](#i-example-request-valid-department-id)
        * [Invalid-Department-ID](#ii-example-request-invalid-department-id)
    1. [ADD DEPARTMENT](#3-add-department)
        * [Unique-Department-ID](#i-example-request-unique-department-id)
        * [Existing-Department-ID](#ii-example-request-existing-department-id)
        * [EMPTY-DATA](#iii-example-request-empty-data)
    1. [Update Department](#4-update-department)
        * [Valid-Department-ID](#i-example-request-valid-department-id-1)
        * [Invalid-Department-ID](#ii-example-request-invalid-department-id-1)
        * [Empty-Data](#iii-example-request-empty-data-1)
    1. [DELETE Department](#5-delete-department)
        * [Valid-Department-ID](#i-example-request-valid-department-id-2)
        * [Invalid-Department-ID](#ii-example-request-invalid-department-id-2)
* [Course-API](#course-api)
    1. [GET COURSE LIST](#1-get-course-list)
        * [GET COURSE LIST](#i-example-request-get-course-list)
    1. [GET COURSE BY ID](#2-get-course-by-id)
        * [Valid-Course-ID](#i-example-request-valid-course-id)
        * [Invalid-Course-ID](#ii-example-request-invalid-course-id)
    1. [ADD Course](#3-add-course)
        * [Unique-Course-ID](#i-example-request-unique-course-id)
        * [Existing-Course-ID](#ii-example-request-existing-course-id)
        * [EMPTY-DATA](#iii-example-request-empty-data-2)
    1. [UPDATE COURSE](#4-update-course)
        * [Valid-Course-ID](#i-example-request-valid-course-id-1)
        * [Invalid-Course-ID](#ii-example-request-invalid-course-id-1)
        * [EMPTY-DATA](#iii-example-request-empty-data-3)
* [Faculty-API](#faculty-api)
    1. [GET FACULTY LIST](#1-get-faculty-list)
        * [GET FACULTY LIST](#i-example-request-get-faculty-list)
    1. [GET FACULTY BY ID](#2-get-faculty-by-id)
        * [GET FACULTY BY ID](#i-example-request-get-faculty-by-id)
        * [Invalid-Faculty-ID](#ii-example-request-invalid-faculty-id)
    1. [ADD FACULTY](#3-add-faculty)
        * [Unique-Faculty-ID](#i-example-request-unique-faculty-id)
        * [Existing-Faculty-ID](#ii-example-request-existing-faculty-id)
        * [Empty-Data-ID](#iii-example-request-empty-data-id)
    1. [UPDATE FACULTY](#4-update-faculty)
        * [Valid-Faculty-ID](#i-example-request-valid-faculty-id)
        * [Invalid-Faculty-ID](#ii-example-request-invalid-faculty-id-1)
        * [EMPTY-DATA](#iii-example-request-empty-data-4)
* [Chat](#chat)
    1. [ADD CHAT](#1-add-chat)
        * [Valid User-ID](#i-example-request-valid-user-id)
    1. [GET CHATS](#2-get-chats)
        * [GET CHATS](#i-example-request-get-chats)
* [Posts](#posts)
    1. [ADD POSTS](#1-add-posts)
        * [ADD POSTS](#i-example-request-add-posts)
    1. [GET POSTS](#2-get-posts)
        * [GET POSTS](#i-example-request-get-posts)
    1. [GET POSTS BY USER ID](#3-get-posts-by-user-id)
        * [GET POSTS BY USER ID](#i-example-request-get-posts-by-user-id)

--------



## User-API

User-CRUD API's



### 1. GET USERS LIST


This API fetches the list of all registered students from the database


***Endpoint:***

```bash
Method: GET
Type: 
URL: localhost:8080/api/v1/user
```



***More example Requests/Responses:***


#### I. Example Request: GET USERS LIST



***Body: None***



#### I. Example Response: GET USERS LIST
```js
{
    "data": [
        {
            "idStudent": 1,
            "firstname": "Sai Sachin",
            "lastname": "Kovuru",
            "department": 111,
            "password": "",
            "email": "kovuru.saisachin@ufl.edu",
            "gender": "male",
            "course": "SE, DBSI, HCI Practical",
            "url": "https://www.linkedin.com/in/saisachinkovuru/",
            "nationality": "India",
            "profile": "Cloud",
            "specialization": "Backend",
            "status": "active",
            "deptName": ""
        },
        {
            "idStudent": 2,
            "firstname": "Prashant",
            "lastname": "Kapri",
            "department": 111,
            "password": "",
            "email": "kapri.prashant@ufl.edu",
            "gender": "male",
            "course": "SE, DBSI, HCI Practical",
            "url": "https://www.linkedin.com/in/prashant-kapri-2b8047122/",
            "nationality": "India",
            "profile": "Cloud",
            "specialization": "Backend",
            "status": "active",
            "deptName": ""
        },
        {
            "idStudent": 3,
            "firstname": "Maitreyi",
            "lastname": "Srinivasan",
            "department": 111,
            "password": "",
            "email": "maitreyi.srinivas@ufl.edu",
            "gender": "female",
            "course": "SE, HCI Research",
            "url": "https://www.linkedin.com/in/ms100/",
            "nationality": "India",
            "profile": "UX-Designer",
            "specialization": "UX_Designing",
            "status": "active",
            "deptName": ""
        },
        {
            "idStudent": 4,
            "firstname": "Noopur",
            "lastname": "Thanvi",
            "department": 111,
            "password": "",
            "email": "thanvi.noopur@ufl.edu",
            "gender": "female",
            "course": "SE, HCI Practical",
            "url": "https://www.linkedin.com/in/noopurthanvi0208/",
            "nationality": "India",
            "profile": "Frontend",
            "specialization": "Frontend",
            "status": "active",
            "deptName": ""
        },
        {
            "idStudent": 5,
            "firstname": "Anirudh",
            "lastname": "Srinivasan",
            "department": 113,
            "password": "",
            "email": "anirudh.srinivas@ufl.edu",
            "gender": "male",
            "course": "Fundamental of Machine-Learning",
            "url": "https://www.linkedin.com/in/anirudh-srinivasan-46149119a/",
            "nationality": "India",
            "profile": "Machine Learning Engineer",
            "specialization": "ML domain",
            "status": "incoming",
            "deptName": ""
        },
        {
            "idStudent": 6,
            "firstname": "Dhrupad",
            "lastname": "Thanvi",
            "department": 112,
            "password": "",
            "email": "thanvi.dhrupad@ufl.edu",
            "gender": "male",
            "course": "Occupational Safety Engineering",
            "url": "https://www.linkedin.com/in/noopurthanvi0208/",
            "nationality": "India",
            "profile": "Safety Engineering",
            "specialization": "Safety Engineer",
            "status": "incoming",
            "deptName": ""
        }
    ]
}
```


***Status Code:*** 200

<br>



### 2. GET USERS WITH DEPT NAME



***Endpoint:***

```bash
Method: GET
Type: 
URL: localhost:8080/api/v1/users
```



***More example Requests/Responses:***


#### I. Example Request: GET USERS WITH DEPT NAME



***Body: None***



#### I. Example Response: GET USERS WITH DEPT NAME
```js
{
    "data": [
        {
            "idStudent": 1,
            "firstname": "Sai Sachin",
            "lastname": "Kovuru",
            "department": 111,
            "password": "",
            "email": "kovuru.saisachin@ufl.edu",
            "gender": "male",
            "course": "SE, DBSI, HCI Practical",
            "url": "https://www.linkedin.com/in/saisachinkovuru/",
            "nationality": "India",
            "profile": "Cloud",
            "specialization": "Backend",
            "status": "active",
            "deptName": "CSE"
        },
        {
            "idStudent": 2,
            "firstname": "Prashant",
            "lastname": "Kapri",
            "department": 111,
            "password": "",
            "email": "kapri.prashant@ufl.edu",
            "gender": "male",
            "course": "SE, DBSI, HCI Practical",
            "url": "https://www.linkedin.com/in/prashant-kapri-2b8047122/",
            "nationality": "India",
            "profile": "Cloud",
            "specialization": "Backend",
            "status": "active",
            "deptName": "CSE"
        },
        {
            "idStudent": 3,
            "firstname": "Maitreyi",
            "lastname": "Srinivasan",
            "department": 111,
            "password": "",
            "email": "maitreyi.srinivas@ufl.edu",
            "gender": "female",
            "course": "SE, HCI Research",
            "url": "https://www.linkedin.com/in/ms100/",
            "nationality": "India",
            "profile": "UX-Designer",
            "specialization": "UX_Designing",
            "status": "active",
            "deptName": "CSE"
        },
        {
            "idStudent": 4,
            "firstname": "Noopur",
            "lastname": "Thanvi",
            "department": 111,
            "password": "",
            "email": "thanvi.noopur@ufl.edu",
            "gender": "female",
            "course": "SE, HCI Practical",
            "url": "https://www.linkedin.com/in/noopurthanvi0208/",
            "nationality": "India",
            "profile": "Frontend",
            "specialization": "Frontend",
            "status": "active",
            "deptName": "CSE"
        },
        {
            "idStudent": 5,
            "firstname": "Anirudh",
            "lastname": "Srinivasan",
            "department": 113,
            "password": "",
            "email": "anirudh.srinivas@ufl.edu",
            "gender": "male",
            "course": "Fundamental of Machine-Learning",
            "url": "https://www.linkedin.com/in/anirudh-srinivasan-46149119a/",
            "nationality": "India",
            "profile": "Machine Learning Engineer",
            "specialization": "ML domain",
            "status": "incoming",
            "deptName": "Electrical Engineering"
        },
        {
            "idStudent": 6,
            "firstname": "Dhrupad",
            "lastname": "Thanvi",
            "department": 112,
            "password": "",
            "email": "thanvi.dhrupad@ufl.edu",
            "gender": "male",
            "course": "Occupational Safety Engineering",
            "url": "https://www.linkedin.com/in/noopurthanvi0208/",
            "nationality": "India",
            "profile": "Safety Engineering",
            "specialization": "Safety Engineer",
            "status": "incoming",
            "deptName": "Industrial and Systems Engineering"
        }
    ]
}
```


***Status Code:*** 200

<br>



### 3. GET USERS BY EMAIL



***Endpoint:***

```bash
Method: GET
Type: 
URL: localhost:8080/api/v1/mail/kovuru.saisachin@ufl.edu
```



***More example Requests/Responses:***


#### I. Example Request: Valid Email



***Body: None***



#### I. Example Response: Valid Email
```js
{
    "data": {
        "idStudent": 1,
        "firstname": "Sai Sachin",
        "lastname": "Kovuru",
        "department": 0,
        "password": "",
        "email": "",
        "gender": "",
        "course": "",
        "url": "",
        "nationality": "",
        "profile": "",
        "specialization": "",
        "status": "",
        "deptName": ""
    }
}
```


***Status Code:*** 200

<br>



#### II. Example Request: Invalid Email



***Body: None***



#### II. Example Response: Invalid Email
```js
{
    "error": "Could not find this student Email ID in our records"
}
```


***Status Code:*** 400

<br>



### 4. GET USER BY ID


This API fetches a particular student's information based on the id provided in the API


***Endpoint:***

```bash
Method: GET
Type: 
URL: localhost:8080/api/v1/user/1
```



***More example Requests/Responses:***


#### I. Example Request: Valid-Student-ID



***Body: None***



#### I. Example Response: Valid-Student-ID
```js
{
    "data": {
        "idStudent": 1,
        "firstname": "Sai Sachin",
        "lastname": "Kovuru",
        "department": 111,
        "password": "$2a$10$7aaYBWMQzf2JAonUVnHQdeLZXDRYmOleuTst/dtmNJHO2oyon8Qr2",
        "email": "kovuru.saisachin@ufl.edu",
        "gender": "male",
        "course": "SE, DBSI, HCI Practical",
        "url": "https://www.linkedin.com/in/saisachinkovuru/",
        "nationality": "India",
        "profile": "Cloud",
        "specialization": "Backend",
        "status": "active",
        "deptName": ""
    }
}
```


***Status Code:*** 200

<br>



#### II. Example Request: Invalid-Student-ID



***Body: None***



#### II. Example Response: Invalid-Student-ID
```js
{
    "error": "Could not find this student ID in our records"
}
```


***Status Code:*** 400

<br>



### 5. REGISTER (ADD USERS)


This API is used to insert student's information into the database after registration(sign-up) using the front-end page.


***Endpoint:***

```bash
Method: POST
Type: RAW
URL: localhost:8080/api/v1/register/
```



***Body:***

```js        
{
            "idStudent": 1,
            "firstname": "SaiSachin",
            "lastname": "Kovuru",
            "department": 111,
            "password": "sachin",
            "email": "kovuru.saisachin@ufl.edu",
            "gender": "male",
            "course": "SE, DBSI, HCI Practical",
            "url": "https://www.linkedin.com/in/saisachinkovuru/",
            "nationality": "India",
            "profile": "Cloud",
            "specialization": "Backend",
            "status": "active"
}
```



***More example Requests/Responses:***


#### I. Example Request: Unique-Mail-ID



***Body:***

```js        
{
            "idStudent": 1,
            "firstname": "Sai Sachin",
            "lastname": "Kovuru",
            "department": 111,
            "password": "sachin",
            "email": "kovuru.saisachin@ufl.edu",
            "gender": "male",
            "course": "SE, DBSI, HCI Practical",
            "url": "https://www.linkedin.com/in/saisachinkovuru/",
            "nationality": "India",
            "profile": "Cloud",
            "specialization": "Backend",
            "status": "active"
}
```



#### I. Example Response: Unique-Mail-ID
```js
{
    "message": "Success"
}
```


***Status Code:*** 200

<br>



#### II. Example Request: EMPTY-DATA



#### II. Example Response: EMPTY-DATA
```js
{
    "error": "EOF"
}
```


***Status Code:*** 400

<br>



#### III. Example Request: Existing-Email



***Body:***

```js        
{
            "idStudent": 1,
            "firstname": "Sai Sachin",
            "lastname": "Kovuru",
            "department": 111,
            "password": "sachin",
            "email": "kovuru.saisachin@ufl.edu",
            "gender": "male",
            "course": "SE, DBSI, HCI Practical",
            "url": "https://www.linkedin.com/in/saisachinkovuru/",
            "nationality": "India",
            "profile": "Cloud",
            "specialization": "Backend",
            "status": "active"
}
```



#### III. Example Response: Existing-Email
```js
{
    "error": "Student already exists with the same email"
}
```


***Status Code:*** 400

<br>



### 6. Update User


This API is used to Update student's information into the database using the front-end page.


***Endpoint:***

```bash
Method: PUT
Type: RAW
URL: localhost:8080/api/v1/user/7
```



***Body:***

```js        
{
            "firstname": "Sai Srujan",
            "lastname": "Kovuru",
            "department": 1,
            "password": "something",
            "email": "kovuru.saisrujan@ufl.edu",
            "gender": "M",
            "course": "SE",
            "url": "https://saisrujan.netlify.app",
            "nationality": "Indian",
            "profile": "Back-end Developer",
            "specialization": "Cloud-Native",
            "status": "alumni"
}
```



***More example Requests/Responses:***


#### I. Example Request: Unique-Mail-ID



***Body:***

```js        
{
            "firstname": "Sai Srujan",
            "lastname": "Kovuru",
            "department": 1,
            "password": "something",
            "email": "kovuru.saisrujan@ufl.edu",
            "gender": "M",
            "course": "SE",
            "url": "https://saisrujan.netlify.app",
            "nationality": "Indian",
            "profile": "Back-end Developer",
            "specialization": "Cloud-Native",
            "status": "alumni"
}
```



#### I. Example Response: Unique-Mail-ID
```js
{
    "message": "Success"
}
```


***Status Code:*** 200

<br>



#### II. Example Request: Existing-Email



***Body:***

```js        
{
            "firstname": "Sai Srujan",
            "lastname": "Kovuru",
            "department": 1,
            "password": "whatever",
            "email": "kovuru.saisachin@ufl.edu",
            "gender": "M",
            "course": "SE",
            "url": "https://saisrujan.netlify.app",
            "nationality": "Indian",
            "profile": "Back-end Developer",
            "specialization": "Cloud-Native",
            "status": "alumni"
}
```



#### II. Example Response: Existing-Email
```js
{
    "error": "Email can not be Updated since student with another ID has the same mail ID"
}
```


***Status Code:*** 400

<br>



#### III. Example Request: Invalid-Student-ID



***Body:***

```js        
{
            "firstname": "Sai Srujan",
            "lastname": "Kovuru",
            "department": 1,
            "password": "something",
            "email": "kovuru.saisrujan@ufl.edu",
            "gender": "M",
            "course": "SE",
            "url": "https://saisrujan.netlify.app",
            "nationality": "Indian",
            "profile": "Back-end Developer",
            "specialization": "Cloud-Native",
            "status": "alumni"
}
```



#### III. Example Response: Invalid-Student-ID
```js
{
    "error": "Could not find this student ID in our records to Update"
}
```


***Status Code:*** 400

<br>



#### IV. Example Request: Empty-Data



#### IV. Example Response: Empty-Data
```js
{
    "error": "EOF"
}
```


***Status Code:*** 400

<br>



### 7. Delete user


This API is used to delete student's information from the database using the front-end page.


***Endpoint:***

```bash
Method: DELETE
Type: 
URL: localhost:8080/api/v1/user/7
```



***More example Requests/Responses:***


#### I. Example Request: Valid-Student-ID



***Body: None***



#### I. Example Response: Valid-Student-ID
```js
{
    "message": "Success"
}
```


***Status Code:*** 200

<br>



#### II. Example Request: Invalid-Student-ID



***Body: None***



#### II. Example Response: Invalid-Student-ID
```js
{
    "error": "Could not find this student ID in our records to Delete"
}
```


***Status Code:*** 400

<br>



### 8. Login



***Endpoint:***

```bash
Method: POST
Type: RAW
URL: localhost:8080/api/v1/login
```



***Body:***

```js        
{
    "Email": "kovuru.saisachin@ufl.edu",
    "Password": "qwertyu"
}
```



***More example Requests/Responses:***


#### I. Example Request: Valid-Credentials



***Body:***

```js        
{
    "Email": "kovuru.saisachin@ufl.edu",
    "Password": "sachin"
}
```



#### I. Example Response: Valid-Credentials
```js
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJFbWFpbCI6ImtvdnVydS5zYWlzYWNoaW5AdWZsLmVkdSIsImV4cCI6MTY1MDE1MjYzMCwiaXNzIjoiQXV0aFNlcnZpY2UifQ.z-pxSHdVJ-NQwvDClQzJUs8IPzSq58vYtBVWvEwn4IY"
}
```


***Status Code:*** 200

<br>



#### II. Example Request: Invalid-Credentials



***Body:***

```js        
{
    "Email": "kovuru.saisachin@ufl.edu",
    "Password": "qwerty"
}
```



#### II. Example Response: Invalid-Credentials
```js
{
    "msg": "Invalid User credentials!! Please verify the entered Email/Password"
}
```


***Status Code:*** 401

<br>



## Department-API

Department CRUD API's



### 1. GET DEPARTMENT LIST


This API fetches the list of all departments from the database


***Endpoint:***

```bash
Method: GET
Type: RAW
URL: localhost:8080/api/v1/department
```



***More example Requests/Responses:***


#### I. Example Request: GET DEPARTMENT LIST



#### I. Example Response: GET DEPARTMENT LIST
```js
{
    "data": [
        {
            "idDepartment": 111,
            "deptName": "CSE"
        },
        {
            "idDepartment": 112,
            "deptName": "Industrial and Systems Engineering"
        },
        {
            "idDepartment": 113,
            "deptName": "Electrical Engineering"
        },
        {
            "idDepartment": 114,
            "deptName": "Info Systems and Operation Management"
        },
        {
            "idDepartment": 115,
            "deptName": "Mechanical/Aerospace Engineering"
        }
    ]
}
```


***Status Code:*** 200

<br>



### 2. GET DEPARTMENT BY ID


This API fetches a particular department's information based on the id provided in the API


***Endpoint:***

```bash
Method: GET
Type: 
URL: localhost:8080/api/v1/department/111
```



***More example Requests/Responses:***


#### I. Example Request: Valid-Department-ID



***Body: None***



#### I. Example Response: Valid-Department-ID
```js
{
    "data": {
        "idDepartment": 111,
        "deptName": "CSE"
    }
}
```


***Status Code:*** 200

<br>



#### II. Example Request: Invalid-Department-ID



***Body: None***



#### II. Example Response: Invalid-Department-ID
```js
{
    "error": "Could not find this Department ID in our records"
}
```


***Status Code:*** 400

<br>



### 3. ADD DEPARTMENT


This API is used to Add Department's information into the database.


***Endpoint:***

```bash
Method: POST
Type: RAW
URL: localhost:8080/api/v1/addDept
```



***Body:***

```js        
{
        "idDepartment": 117,
        "deptName": "Arts"
}
```



***More example Requests/Responses:***


#### I. Example Request: Unique-Department-ID



***Body:***

```js        
{
        "idDepartment": 117,
        "deptName": "Arts"
}
```



#### I. Example Response: Unique-Department-ID
```js
{
    "message": "Success"
}
```


***Status Code:*** 200

<br>



#### II. Example Request: Existing-Department-ID



***Body:***

```js        
{
        "idDepartment": 111,
        "deptName": "CSE"
}
```



#### II. Example Response: Existing-Department-ID
```js
{
    "error": "Department already exists with the same department ID"
}
```


***Status Code:*** 400

<br>



#### III. Example Request: EMPTY-DATA



#### III. Example Response: EMPTY-DATA
```js
{
    "error": "EOF"
}
```


***Status Code:*** 400

<br>



### 4. Update Department


This API is used to Update department's information into the database.


***Endpoint:***

```bash
Method: PUT
Type: RAW
URL: localhost:8080/api/v1/department/117
```



***Body:***

```js        
{
    "idDepartment": 117,
    "deptName": "music"
}
```



***More example Requests/Responses:***


#### I. Example Request: Valid-Department-ID



***Body:***

```js        
{
    "idDepartment": 117,
    "deptName": "music"
}
```



#### I. Example Response: Valid-Department-ID
```js
{
    "message": "Success"
}
```


***Status Code:*** 200

<br>



#### II. Example Request: Invalid-Department-ID



***Body:***

```js        
{
    "idDepartment": 117,
    "deptName": "music"
}
```



#### II. Example Response: Invalid-Department-ID
```js
{
    "error": "Could not find this Department ID in our records to Update"
}
```


***Status Code:*** 400

<br>



#### III. Example Request: Empty-Data



#### III. Example Response: Empty-Data
```js
{
    "error": "EOF"
}
```


***Status Code:*** 400

<br>



### 5. DELETE Department


This API is used to delete Department's Information from the database.


***Endpoint:***

```bash
Method: DELETE
Type: 
URL: localhost:8080/api/v1/department/117
```



***More example Requests/Responses:***


#### I. Example Request: Valid-Department-ID



***Body: None***



#### I. Example Response: Valid-Department-ID
```js
{
    "message": "Success"
}
```


***Status Code:*** 200

<br>



#### II. Example Request: Invalid-Department-ID



***Body: None***



#### II. Example Response: Invalid-Department-ID
```js
{
    "error": "Could not find this Department ID in our records to Delete"
}
```


***Status Code:*** 400

<br>


## Course-API

Course-API's



### 1. GET COURSE LIST


This API fetches the list of all courses from the database


***Endpoint:***

```bash
Method: GET
Type: 
URL: localhost:8080/api/v1/course
```



***More example Requests/Responses:***


#### I. Example Request: GET COURSE LIST



***Body: None***



#### I. Example Response: GET COURSE LIST
```js
{
    "data": [
        {
            "idCourse": 1000,
            "coursename": "SE",
            "idDepartment": 111,
            "idFaculty": 20,
            "facultyname": "Alin Dobra",
            "deptName": "CSE"
        },
        {
            "idCourse": 1001,
            "coursename": "HCI Research",
            "idDepartment": 111,
            "idFaculty": 21,
            "facultyname": "Sharon Chu",
            "deptName": "CSE"
        },
        {
            "idCourse": 1002,
            "coursename": "DBSI",
            "idDepartment": 111,
            "idFaculty": 20,
            "facultyname": "Alin Dobra",
            "deptName": "CSE"
        },
        {
            "idCourse": 1003,
            "coursename": "HCI Practical",
            "idDepartment": 111,
            "idFaculty": 22,
            "facultyname": "Pedro Guillermo Feijóo-García",
            "deptName": "CSE"
        },
        {
            "idCourse": 1004,
            "coursename": "Occupational Safety Engineering",
            "idDepartment": 112,
            "idFaculty": 23,
            "facultyname": "Boyi Hu",
            "deptName": "Industrial and Systems Engineering"
        },
        {
            "idCourse": 1005,
            "coursename": "Fundamental of Machine-Learning",
            "idDepartment": 113,
            "idFaculty": 24,
            "facultyname": "Catia Silva",
            "deptName": "Electrical Engineering"
        },
        {
            "idCourse": 1006,
            "coursename": "Introduction to Python",
            "idDepartment": 114,
            "idFaculty": 25,
            "facultyname": "Kutsal Dogan",
            "deptName": "Info Systems and Operation Management"
        },
        {
            "idCourse": 1007,
            "coursename": "Data Measurement and Analysis",
            "idDepartment": 115,
            "idFaculty": 26,
            "facultyname": "Mark Shaplak",
            "deptName": "Mechanical/Aerospace Engineering"
        }
    ]
}
```


***Status Code:*** 200

<br>



### 2. GET COURSE BY ID


This API fetches a particular course's information based on the id provided in the API.


***Endpoint:***

```bash
Method: GET
Type: 
URL: localhost:8080/api/v1/course/1000
```



***More example Requests/Responses:***


#### I. Example Request: Valid-Course-ID



***Body: None***



#### I. Example Response: Valid-Course-ID
```js
{
    "data": {
        "idCourse": 1000,
        "coursename": "SE",
        "idDepartment": 111,
        "idFaculty": 20,
        "facultyname": "Alin Dobra",
        "deptName": "CSE"
    }
}
```


***Status Code:*** 200

<br>



#### II. Example Request: Invalid-Course-ID



***Body: None***



#### II. Example Response: Invalid-Course-ID
```js
{
    "error": "Could not find this Course ID in our records"
}
```


***Status Code:*** 400

<br>



### 3. ADD Course


This API is used to Add Course's information into the database.


***Endpoint:***

```bash
Method: POST
Type: RAW
URL: localhost:8080/api/v1/addCourse
```



***Body:***

```js        
{
    "coursename": "OperatingSystems",
    "idDepartment": 111,
    "idFaculty": 20,
    "facultyname": "AlinDobra",
    "deptName": "CSE"
}
```



***More example Requests/Responses:***


#### I. Example Request: Unique-Course-ID



***Body:***

```js        
{
    "coursename": "OperatingSystems",
    "idDepartment": 111,
    "idFaculty": 20,
    "facultyname": "AlinDobra",
    "deptName": "CSE"
}
```



#### I. Example Response: Unique-Course-ID
```js
{
    "message": "Success"
}
```


***Status Code:*** 200

<br>



#### II. Example Request: Existing-Course-ID



***Body:***

```js        
{
    "idCourse": 1000,
    "coursename": "SE",
    "idDepartment": 111,
    "idFaculty": 20,
    "facultyname": "AlinDobra",
    "deptName": "CSE"
}
```



#### II. Example Response: Existing-Course-ID
```js
{
    "error": "Course already exists with the same course ID"
}
```


***Status Code:*** 400

<br>



#### III. Example Request: EMPTY-DATA



#### III. Example Response: EMPTY-DATA
```js
{
    "error": "EOF"
}
```


***Status Code:*** 400

<br>



### 4. UPDATE COURSE


This API is used to Update Course's information into the database.


***Endpoint:***

```bash
Method: PUT
Type: RAW
URL: localhost:8080/api/v1/course/5001
```



***Body:***

```js        
{
    "coursename": "Operating-Systems",
    "idDepartment": 111,
    "idFaculty": 20,
    "facultyname": "AlinDobra",
    "deptName": "CSE"
}
```



***More example Requests/Responses:***


#### I. Example Request: Valid-Course-ID



***Body:***

```js        
{
    "coursename": "Operating-Systems",
    "idDepartment": 111,
    "idFaculty": 20,
    "facultyname": "AlinDobra",
    "deptName": "CSE"
}
```



#### I. Example Response: Valid-Course-ID
```js
{
    "message": "Success"
}
```


***Status Code:*** 200

<br>



#### II. Example Request: Invalid-Course-ID



***Body:***

```js        
{
    "coursename": "OperatingSystems",
    "idDepartment": 111,
    "idFaculty": 20,
    "facultyname": "AlinDobra",
    "deptName": "CSE"
}
```



#### II. Example Response: Invalid-Course-ID
```js
{
    "error": "Could not find this Course ID in our records to Update"
}
```


***Status Code:*** 400

<br>



#### III. Example Request: EMPTY-DATA



#### III. Example Response: EMPTY-DATA
```js
{
    "error": "EOF"
}
```


***Status Code:*** 400

<br>

## Faculty-API

Faculty-API's



### 1. GET FACULTY LIST


This API fetches the list of all faculties from the database


***Endpoint:***

```bash
Method: GET
Type: 
URL: localhost:8080/api/v1/faculty
```



***More example Requests/Responses:***


#### I. Example Request: GET FACULTY LIST



***Body: None***



#### I. Example Response: GET FACULTY LIST
```js
{
    "data": [
        {
            "idFaculty": 20,
            "facultyname": "Alin Dobra",
            "idDepartment": 111,
            "info": "https://www.ratemyprofessors.com/ShowRatings.jsp?tid=535689",
            "deptName": "CSE"
        },
        {
            "idFaculty": 21,
            "facultyname": "Sharon Chu",
            "idDepartment": 111,
            "info": "https://www.ratemyprofessors.com/ShowRatings.jsp?tid=2522904",
            "deptName": "CSE"
        },
        {
            "idFaculty": 22,
            "facultyname": "Pedro Guillermo Feijóo-García",
            "idDepartment": 111,
            "info": "https://www.pfeijoo.com/",
            "deptName": "CSE"
        },
        {
            "idFaculty": 23,
            "facultyname": "Boyi Hu",
            "idDepartment": 112,
            "info": "https://www.ratemyprofessors.com/ShowRatings.jsp?tid=2481816",
            "deptName": "Industrial and Systems Engineering"
        },
        {
            "idFaculty": 24,
            "facultyname": "Catia Silva",
            "idDepartment": 113,
            "info": "https://www.ratemyprofessors.com/ShowRatings.jsp?tid=2565118",
            "deptName": "Electrical Engineering"
        },
        {
            "idFaculty": 25,
            "facultyname": "Kutsal Dogan",
            "idDepartment": 114,
            "info": "https://www.ratemyprofessors.com/ShowRatings.jsp?tid=2704225",
            "deptName": "Info Systems and Operation Management"
        },
        {
            "idFaculty": 26,
            "facultyname": "Mark Shaplak",
            "idDepartment": 115,
            "info": "https://www.ratemyprofessors.com/ShowRatings.jsp?tid=352844",
            "deptName": "Mechanical/Aerospace Engineering"
        }
    ]
}
```


***Status Code:*** 200

<br>



### 2. GET FACULTY BY ID


This API fetches a particular faculty's information based on the id provided in the API.


***Endpoint:***

```bash
Method: GET
Type: 
URL: localhost:8080/api/v1/faculty/20
```



***More example Requests/Responses:***


#### I. Example Request: GET FACULTY BY ID



***Body: None***



#### I. Example Response: GET FACULTY BY ID
```js
{
    "data": {
        "idFaculty": 20,
        "facultyname": "Alin Dobra",
        "idDepartment": 111,
        "info": "https://www.ratemyprofessors.com/ShowRatings.jsp?tid=535689",
        "deptName": "CSE"
    }
}
```


***Status Code:*** 200

<br>



#### II. Example Request: Invalid-Faculty-ID



***Body: None***



#### II. Example Response: Invalid-Faculty-ID
```js
{
    "error": "Could not find this Faculty ID in our records"
}
```


***Status Code:*** 400

<br>



### 3. ADD FACULTY


This API is used to Add Faculty's information into the database.


***Endpoint:***

```bash
Method: POST
Type: RAW
URL: localhost:8080/api/v1/addFaculty
```



***Body:***

```js        
{
    "facultyname": "Sridhar Kovuru",
    "idDepartment": 111,
    "info": "Has 20 years of experience in the Computer Science research domain",
    "deptName": "CSE"
}
```



***More example Requests/Responses:***


#### I. Example Request: Unique-Faculty-ID



***Body:***

```js        
{
    "facultyname": "Sridhar Kovuru",
    "idDepartment": 111,
    "info": "Has 20 years of experience in the Computer Science research domain",
    "deptName": "CSE"
}
```



#### I. Example Response: Unique-Faculty-ID
```js
{
    "message": "Success"
}
```


***Status Code:*** 200

<br>



#### II. Example Request: Existing-Faculty-ID



***Body:***

```js        
{
    "idFaculty": 20,
    "facultyname": "AlinDobra",
    "idDepartment": 111,
    "info": "Has 20 years of experience in the Computer Science research domain",
    "deptName": "CSE"
}
```



#### II. Example Response: Existing-Faculty-ID
```js
{
    "error": "faculty already exists with the same faculty ID"
}
```


***Status Code:*** 400

<br>



#### III. Example Request: Empty-Data-ID



#### III. Example Response: Empty-Data-ID
```js
{
    "error": "EOF"
}
```


***Status Code:*** 400

<br>



### 4. UPDATE FACULTY


This API is used to Update Faculty's information into the database.


***Endpoint:***

```bash
Method: PUT
Type: RAW
URL: localhost:8080/api/v1/faculty/26
```



***Body:***

```js        
{
    "idFaculty": 26,
    "facultyname": "Sridhar Kovuru",
    "idDepartment": 111,
    "info": "Has 30 years of experience in the Computer Science research domain",
    "deptName": "CSE"
}
```



***More example Requests/Responses:***


#### I. Example Request: Valid-Faculty-ID



***Body:***

```js        
{
    "idFaculty": 26,
    "facultyname": "Sridhar Kovuru",
    "idDepartment": 111,
    "info": "Has 30 years of experience in the Computer Science research domain",
    "deptName": "CSE"
}
```



#### I. Example Response: Valid-Faculty-ID
```js
{
    "message": "Success"
}
```


***Status Code:*** 200

<br>



#### II. Example Request: Invalid-Faculty-ID



***Body:***

```js        
{
    "idFaculty": 26,
    "facultyname": "Sridhar Kovuru",
    "idDepartment": 111,
    "info": "Has 30 years of experience in the Computer Science research domain",
    "deptName": "CSE"
}
```



#### II. Example Response: Invalid-Faculty-ID
```js
{
    "error": "Could not find this faculty ID in our records to Update"
}
```


***Status Code:*** 400

<br>



#### III. Example Request: EMPTY-DATA



***Body: None***



#### III. Example Response: EMPTY-DATA
```js
{
    "error": "EOF"
}
```


***Status Code:*** 400

<br>

## Chat



### 1. ADD CHAT



***Endpoint:***

```bash
Method: POST
Type: RAW
URL: localhost:8080/api/v1/addChat
```



***Body:***

```js        
{
    "idConnected" : 2,
    "idUser" : 1
}
```



***More example Requests/Responses:***


#### I. Example Request: Valid User-ID



***Body:***

```js        
{
    "idConnected": 6,
    "idUser": 1

}
```



#### I. Example Response: Valid User-ID
```js
{
    "Message": "Data added successfully"
}
```


***Status Code:*** 200

<br>



### 2. GET CHATS



***Endpoint:***

```bash
Method: GET
Type: 
URL: localhost:8080/api/v1/chat
```



***More example Requests/Responses:***


#### I. Example Request: GET CHATS



***Body: None***



#### I. Example Response: GET CHATS
```js
{
    "data": [
        {
            "idConnected": 2,
            "idUser": 1,
            "firstname": "Prashant",
            "lastname": "Kapri"
        },
        {
            "idConnected": 3,
            "idUser": 1,
            "firstname": "Maitreyi",
            "lastname": "Srinivasan"
        },
        {
            "idConnected": 4,
            "idUser": 1,
            "firstname": "Noopur",
            "lastname": "Thanvi"
        },
        {
            "idConnected": 5,
            "idUser": 1,
            "firstname": "Anirudh",
            "lastname": "Srinivasan"
        },
        {
            "idConnected": 6,
            "idUser": 1,
            "firstname": "Dhrupad",
            "lastname": "Thanvi"
        }
    ]
}
```


***Status Code:*** 200

<br>

## Posts



### 1. ADD POSTS



***Endpoint:***

```bash
Method: POST
Type: RAW
URL: localhost:8080/api/v1/addPost
```



***Body:***

```js        
{
    "idUser": 3,
    "description": "UX-Desigining",
    "title": "Who is teachin UX-Desigining course for Fall-2022?",
    "category": "doubt"
}
```



***More example Requests/Responses:***


#### I. Example Request: ADD POSTS



***Body:***

```js        
{
    "idUser": 1,
    "description": "Summer 2022 courses availability in in Computer Science?",
    "title": "Are there any courses that are being offered by Computer Science for Summer semester?",
    "category": "doubt"
}
```



#### I. Example Response: ADD POSTS
```js
{
    "message": "Success"
}
```


***Status Code:*** 200

<br>



### 2. GET POSTS



***Endpoint:***

```bash
Method: GET
Type: RAW
URL: localhost:8080/api/v1/post/
```



***More example Requests/Responses:***


#### I. Example Request: GET POSTS



#### I. Example Response: GET POSTS
```js
{
    "data": [
        {
            "idPost": 1,
            "idUser": 1,
            "description": "Are there any courses that are being offered by Computer Science for Summer semester?",
            "title": "Summer 2022 courses availability in in Computer Science?",
            "category": "doubt",
            "timestamp": "2022-04-15T23:56:44Z",
            "firstname": "Sai Sachin",
            "lastname": "Kovuru"
        },
        {
            "idPost": 2,
            "idUser": 1,
            "description": "What are the core courses available for FALL 2022?",
            "title": "Fall 2022 courses availability in in Computer Science?",
            "category": "doubt",
            "timestamp": "2022-04-15T23:57:24Z",
            "firstname": "Sai Sachin",
            "lastname": "Kovuru"
        },
        {
            "idPost": 3,
            "idUser": 1,
            "description": "Is Alin Dobra teaching DSOP course for FALL 2022?",
            "title": "Fall 2022 DSOP?",
            "category": "doubt",
            "timestamp": "2022-04-15T23:57:57Z",
            "firstname": "Sai Sachin",
            "lastname": "Kovuru"
        },
        {
            "idPost": 4,
            "idUser": 2,
            "description": "Is Alin Dobra teaching AOA course for FALL 2022?",
            "title": "Fall 2022 DSOP?",
            "category": "doubt",
            "timestamp": "2022-04-15T23:58:09Z",
            "firstname": "Prashant",
            "lastname": "Kapri"
        },
        {
            "idPost": 5,
            "idUser": 3,
            "description": "Who is teachin UX-Desigining course for Fall-2022?",
            "title": "UX-Desigining",
            "category": "doubt",
            "timestamp": "2022-04-15T23:58:22Z",
            "firstname": "Maitreyi",
            "lastname": "Srinivasan"
        }
    ]
}
```


***Status Code:*** 200

<br>



### 3. GET POSTS BY USER ID



***Endpoint:***

```bash
Method: GET
Type: 
URL: localhost:8080/api/v1/post/1
```



***More example Requests/Responses:***


#### I. Example Request: GET POSTS BY USER ID



***Body: None***



#### I. Example Response: GET POSTS BY USER ID
```js
{
    "data": [
        {
            "idPost": 1,
            "idUser": 1,
            "description": "Are there any courses that are being offered by Computer Science for Summer semester?",
            "title": "Summer 2022 courses availability in in Computer Science?",
            "category": "doubt",
            "timestamp": "2022-04-15T23:56:44Z",
            "firstname": "Sai Sachin",
            "lastname": "Kovuru"
        },
        {
            "idPost": 2,
            "idUser": 1,
            "description": "What are the core courses available for FALL 2022?",
            "title": "Fall 2022 courses availability in in Computer Science?",
            "category": "doubt",
            "timestamp": "2022-04-15T23:57:24Z",
            "firstname": "Sai Sachin",
            "lastname": "Kovuru"
        },
        {
            "idPost": 3,
            "idUser": 1,
            "description": "Is Alin Dobra teaching DSOP course for FALL 2022?",
            "title": "Fall 2022 DSOP?",
            "category": "doubt",
            "timestamp": "2022-04-15T23:57:57Z",
            "firstname": "Sai Sachin",
            "lastname": "Kovuru"
        }
    ]
}
```


***Status Code:*** 200

<br>