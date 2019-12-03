# Team2 project increment4 report
Jiaqing Lyu, ClassID: 14 Anh Nguyen, ClassID: 19<br/>
Mohit Tirumala, ClassID: 24 Srujan Tirupally, ClassID: 25

***
# Detailed Designing of Features
## 1. Tools used and Architecture:
* Ionic 5.0.4
* Ionic Cordova
* Angular 6.11.3
* WebStorm
* Firebase database
* Programming language: JavaScript, TypeScript, HTML/CSS
## 2. Inplemented functions in the Increment3:
* Extract text from selected picture by using OCR
* Get a Json file which contains a user's question list
* Generate a PDF file of a question paper
* Download the PDF file of a question paper
## 3. Implemented functions in the Increment4:
* As a registed user, I want to generate questions by entering text.
## 4. User stories and use cases:
### User stories:
* As a registed user, I want to generate questions by entering text.
### User cases:
#### (1) Usecase Name:
##### Actors:
* Registed User
* System Database
* Rest API
##### Triggers:
* The user wants to create questions from text.
##### Pre-conditions:
* A text input is required 
* The user is a registed user
##### Post-conditions:
* The user will get questions which are created by API.
##### Normal Flow:
1. The user clicks on the "Generate Question" on the menu.
2. The user enters "Subject" and "Text".
3. The system will return a list of generated questions.
# Class Diagram & Sequence Diagram
## Class Diagram for increment 4:
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/uml_4.png)<br/>
We added GenerateQuestion() functions.
## Sequence Diagram:
* The process of generating questions from text.<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/sequence%20diagram.png)<br/>
# Implementation
## Screenshots of running
### Generate questions
* Click on "Generate Question" button<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/generate_questions1.PNG)<br/>

* Enter text and subject<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/generate_questions2.PNG)<br/>

* Select questions<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/generate_questions3.PNG)<br/>

* Result: selected questions are added <br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/generate_questions_result.PNG)<br/>
***
# Existing Design/Services/REST API
## The custom API
https://question-generator-260900.appspot.com/generate?text=this%20is%20an%20api <br/>
Github link: https://github.com/anhnguyent93/QuestionsGenerationAPI <br/>
This API is implemented using Python and Flask Framework and deployed using Google App Engine.<br/>
## Firebase

***
# Project Management
## Work Completed:
### Description:
* Generate question function
### Responsibility:
* Jiaqing Lyu(class id: 14): UI redesign, Diagram design, usecases design, wiki and document writing 
* Anh Nguyen(class id: 19): generate_question function implementation, pre-work bug-fixing, usecases design
* Mohit Tirumala(ClassID: 24): Try to generate Quiz.
* Srujan Tirupally(ClassID: 25): PDF stuff page
### Time cost(hours):
* 2 days on designing diagrams and logic in the project
* 4 days on programming
* 1 day for testing
* 1 day for writing documents
### Contribution:
* Jiaqing Lyu(class id: 14): OCR page implementation, UI redesign, Diagram design, usecases design, wiki and document writing 
* Anh Nguyen(class id: 19): Generate_question function implementation, pre-work bug-fixing, usecases design
* Mohit Tirumala(ClassID: 24): Testing and Documentation helping.
* Srujan Tirupally(ClassID: 25):PDF create and PDF download
## Future work:
### Description:
* Generate questions automatically by the keyword 
* Gathering data from the Internet for the question papers
#### Functions: 
### Responsibility:
* Jiaqing Lyu(class id: 14): class diagrams, UI design
* Anh Nguyen(class id: 19): Bug fixing, Help generation function
* Mohit Tirumala(ClassID: 24): Helps with presentation.
* Srujan Tirupally(ClassID: 25): Helps with presentation.
### Time cost:
* System and diagrams design: 1 day
* Programming&Coding: 4 days
* Testing: 2 days
* Report and wiki: 2 days
*** 
# Reference
* Angular doc
* Ionic doc
* Firebase doc
* Cordova doc



