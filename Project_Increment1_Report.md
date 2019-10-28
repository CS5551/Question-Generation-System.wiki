# Team2_Project_Increment1 Report </br>
Jiaqing Lyu, ClassID: 14		Anh Nguyen, ClassID: 19<br/>
Mohit Tirumala, ClassID: 24	Srujan Tirupally, ClassID: 25

***

# Detailed Designing of Features
## 1. Used tools and Architecture:
* This is a Web application which can be run at multi-platform of smart phones
* Framework: Ionic 1.0.4 & Angular 6.11.3
* Programming languages: JavaScript, TypeScript, HTML/SCSS
* Database: Firebase
*Developement tool: WebStorm<br/>
## 2. Implemented functions in this increment:
* Register and Log in
* Create paper questions by the user himself
* The question paper will have categories <br/>
## 3. User stories and use cases:
### User stories:
* As a user, I want to register so that I can have an account
* As a user, I want to log in with my email and password so that I can operate as a signed user.
* As a user, I want to creat questions for a paper.
### Use cases:
#### (1) Use Case Name: Register
##### Actors: 
* Unregisted User
* Management System
##### Triggers:
* The user wants to register as a new member.
##### Post-conditions:
* The user will have a own account.
##### Pre-conditions:
* The user doesn't register before.
##### Normal Flow:
1. The user click on "Register"
2. The user input his email and password
3. The user click to submit
4. The system saves the data and return 

#### (2) Use Case Name: Login
##### Actors: 
* Unregisted User
##### Triggers:
* The user wants to login with email and password.
##### Post-conditions:
* The user logs in.
##### Pre-conditions:
* The user has an account.
##### Normal Flow:
1. The user input email and password
2. The user click on "confirm"
3. The system checks the password and email then returns
#### (3) Use Case Name: Create Questions
##### Actors: 
* Unregisted User
##### Triggers:
* The user wants to create some questions for the paper.
##### Post-conditions:
* The user adds some questions with answers.
##### Pre-conditions:
* The user has logged in.
##### Normal Flow:
1. The user click on the button to generate questions
2. The user input the description and selections of questions
3. The user click on confirm button to submit the question
4. The system saves the question into database and returns
# Class diagram and sequence diagram:
## Class diagram for increment1:<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/972aaaf5-d7b0-4a4d-9f3a-1de8b5c9e73a.jpg)
## Sequence diagram 
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/sequence%20diagram.png)

***
# Implementation
## Source code files:
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/6.png)
## Screenshots of app running on mobile service
### Login page:
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/1.png)
### Register page:
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/2.png)
### Register with email:
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/3.png)
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/4.png)
### Add a question
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/q1.png)
### Succeessfully added a question and the question is shown in the list:
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/q2.png)

***

# Testing
1. Login
* If the box is empty:<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/test%20login.png)
* If the email is in bad format:<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/test%20login2.png)
2. Register
* If the password is not valid:<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/test1.png)
3. Question Creation
* If the info is not all typed:<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/test2.png)<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/test3.png)

***

# Existing Design/Services/REST API
*Firebase database
# Project Management
## Work Completed:
### Description
* The Login function
* The Register function
* Add question function
* List question funcion
* Basic UI designing
* Firebase database using
### Responsibility
* Jiaqing Lyu(class id: 14): Works on diagrams and usecases designing and Testing and documents.
* Anh Nguyen(class id: 19): Works on app implementation and programming
* Mohit Tirumala(ClassID: 24):Database and UI design
* Srujan Tirupally(ClassID: 25):Helps with document and diagram
### Time cost(hours)
* 3 hours on designing classes and use cases
* 6 hours on programming
* 1 hour on testing
* 3 hours on writing report
### Contribution
* Jiaqing Lyu(class id: 14): Works on diagrams and usecases designing and Testing and documents.
* Anh Nguyen(class id: 19): Works on app implementation and programming
* Mohit Tirumala(ClassID: 24):Database and UI design
* Srujan Tirupally(ClassID: 25):Helps with document and diagram
## Work to be completed
### Description
#### Functions
* Question Insertion: User can insert questions with their features: difficulty, subject, chapter, type. This system allows user importing questions from files (.json, .xml, etc). 
* Random Paper Generator: This system automatically chooses random questions to create paper according to the selected difficulty level.
* Upload Picture: User can input his own hand-written question paper’ s picture into the system and ask for the generated paper.
* Image Extraction: The system generates question paper by extracting text information from the picture of user.
* File Creation: The system exports the question paper in a pdf file.
* Emailing: The file can be emailed to users.
#### Documents:
* 2 realeases' report
### Responsibility
* Jiaqing Lyu(class id: 14):UI designing, front-end, documents.
* Anh Nguyen(class id: 19): System design, Back-end, API calling, logical method.
* Mohit Tirumala(ClassID: 24):Database, testing and documents.
* Srujan Tirupally(ClassID: 25):Debug, help coding and documents.
### Time cost(hours)
* System design: 1 hour
* Coding methods: 10 hours(estimate)
* Testing: 2 hour
* Writing report: 3 hours
# References
* Angular guide
* Ionic guide
* Firebase documents