# Team2 project increment2 report
Jiaqing Lyu, ClassID: 14 Anh Nguyen, ClassID: 19<br/>
Mohit Tirumala, ClassID: 24 Srujan Tirupally, ClassID: 25

***
# Detailed Designing of Features
## 1. Tools used and Architecture:
* Ionic 5.0.4
* Angular 6.11.3
* WebStorm
* Firebase database
* Programming language: JavaScript, TypeScript, HTML/CSS
## 2. Implemented functions in the Increment1:
* Register as a new user
* Login as a registered user
* Creating questions 
* List questions
## 3. Inplemented functions in the Increment2:
* Edit questions of the paper
* Delete questions from the database
* Generate a paper with questions which are created before
## 4. User stories and use cases:
### User stories:
* As a registed user, I want to edit the question which I have created before.
* As a registed user, I want to delete a question which I have created before.
* As a registed user, I want to generate a quastion paper with the questions in the database.
### User cases:
#### (1) Usecase Name: Edit_Question
##### Actors:
* Registed User
* System database
##### Triggers:
* The user wants to edit a question.
##### Pre-conditions:
* The question that the user wants to edit has been created before.
* The user is a registed user
##### Post-conditions:
* The user will edit a question, in its name or difficulty levels etc.
##### Normal Flow:
1. The user clicks on "Edit" beside the question shown in the list
2. The user changes the infomation about the question in the Edit page
3. The user clicks on the submit button
4. The database will update and the question is edited
#### (2) Usecase Name: Delete
##### Actors:
* Registed User
* System database
##### Triggers:
* The user wants to delete a question.
##### Pre-conditions:
* The question that the user wants to delete has been created before.
* The user is a registed user
##### Post-conditions:
* The user will delete a question then the question will dispear from the database.
##### Normal Flow:
1. The user clicks on the question shown in the list
2. The user clicks "delete" button
3. The database will update and the question is deleted
#### (3) Usecase Name: Generate Paper
##### Actors:
* Registed User
* System 
##### Triggers:
* The user wants to generate a question paper with the created questions.
##### Pre-conditions:
* There are questions that has been created before.
* The user is a registed user
##### Post-conditions:
* The user will use the created questions to generate a question paper.
##### Normal Flow:
1. The user clicks on "Generate Paper" button
2. The user choose questions to generate the paper
3. The user clicks on the confirm button
4. The system will create a paper with questions chosen by the user
# Class Diagram & Sequence Diagram
## Class Diagram for increment2:
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/7.png)<br/>
We added EditQuestion(), DeleteQuestion() and GeneratePaper() functions.
## Sequence Diagram:
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/sequence%20diagram.png)<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/8.png)<br/>
The process of Edit, Delete and Generation.
# Implementation
## Screenshots of running
### The new component of paper and question delete/edit
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/9.png)<br/>
### New sidebar with new functions
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/10.png)<br/>
### Question list page with delete and edit button
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/11.png)<br/>
### Edit a question
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/12.png)<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/13.png)<br/>
### Delete a question
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/14.png)<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/15.png)<br/>
### Create a new paper
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/16.png)<br/>
shown in the database:<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/17.png)<br/>
### paper list
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/18.png)<br/>

***

# Testing
### 1. Paper_create():
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/19.png)<br/>
### 2. If any information is not valid in the text area:
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/20.png)<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/21.png)<br/>

***
# Existing Design/Services/REST API
## Firebase

***
# Project Management
## Work Completed:
### Description:
* The question-edit function
* The question-delete function
* The paper-generation function
* The paper-list function
* Logic in database design
### Responsibility:
* Jiaqing Lyu(class id: 14): Diagram desig, usecases design, wiki and document writing 
* Anh Nguyen(class id: 19): Works on app implementation and programming
* Mohit Tirumala(ClassID: 24):Database and UI design
* Srujan Tirupally(ClassID: 25):Helps with document and diagram
### Time cost(hours):
* 2 days on designing diagrams and logic in the project
* 7 days on programming
* 1 day for testing
* 2 days for writing documents
### Contribution:
* Jiaqing Lyu(class id: 14): Diagram desig, usecases design, wiki and document writing 
* Anh Nguyen(class id: 19): Works on app implementation and programming
* Mohit Tirumala(ClassID: 24):Database and UI design
* Srujan Tirupally(ClassID: 25):Helps with document and diagram
## Work to be completed:
### Description:
#### Functions:
* Paper: Show the paper details, with questions inside
* Random generation: Generate a paper randomly with the questions
* Upload Picture: User can input his own hand-written question paper’ s picture into the system and ask for the generated paper.
* Image Extraction: The question will be extracted from the picture uploaded by the user.
### Responsibility:
* Jiaqing Lyu(class id: 14): Diagram desig, usecases design, wiki and document writing 
* Anh Nguyen(class id: 19): Works on app implementation and programming
* Mohit Tirumala(ClassID: 24):Database and UI design
* Srujan Tirupally(ClassID: 25):Helps with document and diagram
### Time cost:
* System and diagrams design: 2 days
* Programming&Coding: 8 days
* Testing: 2 days
* Report and wiki: 2 days
*** 
# Reference
* Angular guide
* Ionic guide
* Firebase guide



