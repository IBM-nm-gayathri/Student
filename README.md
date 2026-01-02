INTRODUCTION:

The objective of the Day 3 KT task is to understand and implement CRUD (Create, Read, Update, Delete) operations using Node.js and Express.js. This task helps in understanding backend development,REST APIs, routing, controllers, and testing APIs using postman

TECHNOLOGIES USED
• Node.js 
• Express.js
• JavaScript 
• Postman 
• Git & GitHub 
• Visual Studio Code 

PROJECT FOLDER STRUCTURE 

student-crud-api 
│
├── controllers 
	 └── studentController.js 
├── routes
 	 └── studentRoutes.js
├── data 
	└── students.js
├── server.js 
├── package.json


 1.PROJECT INITIALIZATION
 • Created a Node.js project using npm init
 • Installed Express using npm install express
 • Created server.js as entry point 
 
 2.SERVER SETUP 
 • Imported Express 
 • Created an Express app 
 • Used express.json() middleware 
 • Started server on port 3000 

 3.ROUTES CREATION 
 • Created studentRoutes.js 
 • Defined routes for GET, POST, PUT, DELETE 
 • Used Express Router 

 4.CONTROLLER LOGIC 
 • Created studentController.js 
 • Implemented: 
	- getStudents 
	- getStudentById 
	- addStudent 
	- updateStudent 
	- deleteStudent 
 • Used array-based data storage 

 5.DATA FILE 
 • Created students.js 
 • Stored student data in array format 
 • Exported array using module.exports
