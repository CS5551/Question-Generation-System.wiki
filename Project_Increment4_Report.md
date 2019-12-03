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

## 4. User stories and use cases:
### User stories:
* As a registed user, I want to generate questions by scanning my hand-write version
### User cases:
#### (1) Usecase Name:
##### Actors:
* Registed User
* Ionic Cordova
##### Triggers:
* The user wants to 
##### Pre-conditions:
* 
##### Post-conditions:
* The user will get 
##### Normal Flow:
1. The user ...
#### (2) Usecase Name: 
##### Actors:
* Registed User
* System database
##### Triggers:
* The user wants to 
##### Pre-conditions:
* 
##### Post-conditions:
* The user will get ...
##### Normal Flow:
1. The user 
2. 
# Class Diagram & Sequence Diagram
## Class Diagram for increment 4:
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
### 1. test case name
testing code here
### 2. 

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
* Mohit Tirumala(ClassID: 24): Try to generate Quiz.
* Srujan Tirupally(ClassID: 25):PDF stuff page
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



