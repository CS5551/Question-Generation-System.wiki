# Team2 project increment3 report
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
## 2. Inplemented functions in the Increment2:
* Edit questions of the paper
* Delete questions from the database
* Generate a paper with questions which are created before
## 3. Implemented functions in the Increment3:
* Extract text from selected picture by using OCR
* Get a Json file which contains a user's question list
* Generate a PDF file of a question paper
* Download the PDF file of a question paper
## 4. User stories and use cases:
### User stories:
* As a registed user, I want to generate questions by scanning my hand-write version
* As a registed user, I want to get my questions in a file so that I can send to another user
* As a registed user, I want to generate a PDF file for my paper
* As a registed user, I want to download my PDF paper
### User cases:
#### (1) Usecase Name: OCR
##### Actors:
* Registed User
* Ionic Cordova
##### Triggers:
* The user wants to get text from a picture.
##### Pre-conditions:
* There is a picture with text can be selected
* The user is a registed user
##### Post-conditions:
* The user will get the text in the picture
##### Normal Flow:
1. The user clicks on "select picture" button
2. The user chooses the source to get the picture
3. The user clicks on the "recognize Picture" button
4. The system returns the text in the picture
#### (2) Usecase Name: Get_Question
##### Actors:
* Registed User
* System database
##### Triggers:
* The user wants to get his question list
##### Pre-conditions:
* There is a question list that created by the user
* The user is a registed user
##### Post-conditions:
* The user will get the question list in a json file
##### Normal Flow:
1. The user clicks on the "get question" button
2. The system will return a json file includes the question list
#### (3) Usecase Name: Generate_PDF
##### Actors:
* Registed User
* Ionic File
##### Triggers:
* The user wants to generate a PDF file of the question paper.
##### Pre-conditions:
* There is a question paper that has been created before.
* The user is a registed user
##### Post-conditions:
* The user will create a PDF file of the question paper.
##### Normal Flow:
1. The user clicks on "Edit paper" button
2. The user clicks on "Create PDF" button
3. The system will create a PDF of the paper chosen by the user
#### (3) Usecase Name: Download_PDF
##### Actors:
* Registed User
* Ionic File
##### Triggers:
* The user wants to download a PDF file of the question paper.
##### Pre-conditions:
* There is a PDF paper that has been created before.
* The user is a registed user
##### Post-conditions:
* The user will download a PDF file of the question paper.
##### Normal Flow:
1. The user clicks on "Edit paper" button
2. The user clicks on "download PDF" button
3. The system will return a PDF of the paper chosen by the user
# Class Diagram & Sequence Diagram
## Class Diagram for increment 3:
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/22.png)<br/>
We added GetQuestion(),CreatePDF(), DownloadPDF() and textOCR() functions.
## Sequence Diagram:
* The process of get question json file and create/download PDF file.<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/23.png)<br/>
* The process of using OCR to get text.<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/24.png)<br/>
# Implementation
## Screenshots of running
### The new component of OCR 
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/25.png)<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/26.png)<br/>
### Using OCR
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/27.png)<br/>
* Select an image.<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/28.png)<br/>
* Get the text.<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/29.png)<br/>
### Create/download PDF
* Click on the create button.<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/30.png)<br/>
* Click on the download button and get the pdf file<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/31.png)<br/>

### Import and export questions
* Click on "Export Questions" button<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/export.PNG)<br/>

* Select json file to import questions<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/import1.PNG)<br/>

* List of questions in json file<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/import2.PNG)<br/>

* Select questions<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/import3.PNG)<br/>

* Result: selected questions are added <br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/import4.PNG)<br/>

### Newly designed UI
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/32.png)<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/33.png)<br/>
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/34.png)<br/>


***

# Testing
### 1. OCR: recognize():
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/35.png)<br/>
### 2. download PDF:
![](https://github.com/CS5551/Question-Generation-System/blob/master/pic/36.png)<br/>

***
# Existing Design/Services/REST API
## Ionic Cordova plugin
### OCR-mobile, camera, File
## Firebase

***
# Project Management
## Work Completed:
### Description:
* OCR extract text function
* Get question function
* Create PDF function
* Download PDF function
* UI redesign
### Responsibility:
* Jiaqing Lyu(class id: 14): OCR page implementation, UI redesign, Diagram design, usecases design, wiki and document writing 
* Anh Nguyen(class id: 19): Get_question function implementation, pre-work bug-fixing, usecases design
* Mohit Tirumala(ClassID: 24): Tried generating Quize.
* Srujan Tirupally(ClassID: 25):PDF create and PDF download
### Time cost(hours):
* 2 days on designing diagrams and logic in the project
* 10 days on programming
* 1 day for testing
* 1 day for writing documents
### Contribution:
* Jiaqing Lyu(class id: 14): OCR page implementation, UI redesign, Diagram design, usecases design, wiki and document writing 
* Anh Nguyen(class id: 19): Get_question function implementation, pre-work bug-fixing, usecases design
* Mohit Tirumala(ClassID: 24): Testing and Documentation helping.
* Srujan Tirupally(ClassID: 25):PDF create and PDF download
## Work to be completed:
### Description:
#### Functions:
* Help generation: Generate a paper with the key word 
* OCR into question: Text from OCR can be added as questions into database
* UI upgrade
### Responsibility:
* Jiaqing Lyu(class id: 14): OCR jobs, class diagrams, UI design
* Anh Nguyen(class id: 19): Bug fixing, Help generation function
* Mohit Tirumala(ClassID: 24): Helps with presentation.
* Srujan Tirupally(ClassID: 25): Helps with presentation.
### Time cost:
* System and diagrams design: 2 days
* Programming&Coding: 8 days
* Testing: 2 days
* Report and wiki: 2 days
*** 
# Reference
* Angular doc
* Ionic doc
* Firebase doc
* Cordova doc



