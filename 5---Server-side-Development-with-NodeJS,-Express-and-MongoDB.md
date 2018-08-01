Expected Background
You should have good working knowledge of:
JavaScript
Good knowledge of ES 5 is necessary
ES 2015 + preferred (at least arrow functions)
Preferrably completed at least the Angular course in the specialization
To understand the Front-end side of the story
Web Design	Web Development
Design
User Interface (UI) / User Experience (UX) Design
Visual Design
Prototyping
Colors, Graphics and Animation
Development, Building and Deployment
Web UI Frameworks: Bootstrap 4
JavaScript Frameworks: Angular
Hybrid Mobile Frameworks: Ionic, Cordova and NativeScript
Server-side Development: Node + Express + MongoDB
Full Stack Web Development
FA Knowledge Base > Course #5 - Server-side Development with NodeJS, Express and MongoDB > image2018-5-18 13:51:16.png
Objectives and Outcomes
In this exercise, you will learn to set up the Node.js environment, a popular Javascript based server framework, and node package manager (NPM) on your machine. To learn more about NodeJS, you can visit https://nodejs.org. For this course, you need to install Node.js on your machine. At the end of this exercise, you will be able to:
Complete the set up of Node.js and NPM on your machine
Verify that the installation was successful and your machine is ready for using Node.js and NPM.
Installing Node
To install Node on your machine, go to https://nodejs.org and click on the Download button. Depending on your computer's platform (Windows, MacOS or Linux), the appropriate installation package is downloaded.
Note: On Windows machines, you may need to configure your PATH environmental variable in case you forgot to turn on the add to PATH during the installation steps.
Verifying the Node Installation
Open a terminal window on your machine. If you are using a Windows machine, open a cmd window or PowerShell window with admin privileges.
To ensure that your NodeJS setup is working correctly, type the following at the command prompt to check for the version of Node and NPM

node -v
      
npm -v
Conclusions
At the end of this exercise, your machine is now ready with the Node installed for further development.

Node.js and Node modules
Node Modules
JavaScript Modules
JavaScript does not define a standard library
CommonJS API fills this gap by defining APIs for common application needs
It defines a module format
Node follows the CommonJS module specification
JavaScript, when it is first designed was meant to be a script language to be used within the browser. Now javaScript is being used for writing applications, both to be run using frameworks within the browser, and also to run applications on the server side.
JavaScript originally was never designed with any common libraries. If you look at standard programming language like C, C++, Java, and so on, they all have standard libraries that enable you to access the underlying hardware. And also provide as structured way of organization the application into multiple files and then combining them together when you create an application. JavaScript never had any of this support when it began. Because as we understand JavaScript was not designed for the purpose for which it is being today.
But of course, people understood the difficulties when you need to expand JavaScript beyond a single file which is used as a scripting language for the browser. Now, if you have a very large JavaScript application, it becomes cumbersome to write the entire code in one single file. And obviously you want the results to be able to break your application into multiple facts. Now unlike traditional programming languages, JavaScript never had a way of contributing the code into multiple files and then combining them together. So this is where the CommonJS format defines a module format that can be used for breaking up your JavaScript application into multiple files. And within JavaScript, with the CommonJS format, each file becomes its own Node module.
Node Modules
Each file in Node is its own module
The module variable gives access to the current module definition in a file
The module.exports variable determines the export from the current module
The require function is used to import a module
Node Modules Types
File-base Modules
Core Modules
Part of core Node
Examples: path, fs, os, util, ...
External Node modules
Third-party modules
Installed using NPM
node_modules folder in your Node application
Using Node Modules
Include them using require function
File-based modules: 
require('./module_name')
Specify the relative path to the file
Core and External modules:
require('module_name')
Looks for external modules in:
./node_modules, ../node_modules, ../,,/node_modules,... (
Up the folder hierarchy until the module is found

exports.perimeter = (x,y) => (2*(x+y));
exports.area = (x,y) => (x*y);
In above example, exports itself is also a shortened version of module.exports. If you don't want to use module.exports completely but just want to exports, then this is another way of writing those items that are exported from the current Node modules.
var rect = require('./rectangle');
 
...
So this is specifying that the rectangle module is going to be important in here. This is how we would define Node modules, and this is an example of a file-based Node module.

Objectives and Outcomes
In this exercise, you will learn about writing Node applications using JavaScript and also learn about the basics of Node modules. At the end of this exercise, you will be able to:
Write a simple Node application in JavaScript.
Understand the basics of Node modules and write simple file-based Node modules
Starting a Node Application
Go to a convenient location on your computer and create a folder named NodeJS. Then move to this folder.
Now create a folder named node-examples and then move into this folder.
At the prompt, type the following to initialize a package.json file in the node-examples folder:

npm init

Accept the standard defaults suggested and then update the package.json file until you end up with the file containing the following:

{
  "name": "node-examples",
  "version": "1.0.0",
  "description": "Simple Node Examples",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "node index"
  },
  "author": "Jogesh Muppala",
  "license": "ISC"
}

Create a file named index.js and add the following code to this file:

var rect = {
	perimeter: (x, y) => (2*(x+y)),
	area: (x, y) => (x*y)
};
function solveRect(l,b) {
    console.log("Solving for rectangle with l = " + l + " and b = " + b);
    if (l <= 0 || b <= 0) {
        console.log("Rectangle dimensions should be greater than zero:  l = "
               + l + ",  and b = " + b);
    }
    else {
	    console.log("The area of the rectangle is " + rect.area(l,b));
	    console.log("The perimeter of the rectangle is " + rect.perimeter(l,b));
    }
}
solveRect(2,4);
solveRect(3,5);
solveRect(0,5);
solveRect(-3,5);

To run the Node application, type the following at the prompt:

npm start

A Simple Node Module
Now, create a file named rectangle.js, and add the following code to it:

exports.perimeter =  (x, y) => (2*(x+y));
exports.area = (x, y) => (x*y);

Then, update index.js as follows:

var rect = require('./rectangle');
 
function solveRect(l,b) {
    console.log("Solving for rectangle with l = " + l + " and b = " + b);
    if (l <= 0 || b <= 0) {
        console.log("Rectangle dimensions should be greater than zero:  l = "
               + l + ",  and b = " + b);
    }
    else {
	    console.log("The area of the rectangle is " + rect.area(l,b));
	    console.log("The perimeter of the rectangle is " + rect.perimeter(l,b));
    }
}
solveRect(2,4);
solveRect(3,5);
solveRect(0,5);
solveRect(-3,5);

Run the Node application like before and observe that the result will be the same.
Conclusions
In this exercise, you learnt about writing simple Node applications in JavaScript. Thereafter you learnt about writing a simple Node module and use it within your Node application.
Callbacks and Error Handling
What are callbacks and why are they essential for supporting asynchronous computation that is very useful when we write Node.js application? How is error handling done in Node application?
Two Salient Features of JavaScript
First-class functions: A function can be treated the same way as any other variable. And hence, functions can be passed around as parameters inside function calls to other functions. And that essentially allows us to send in functions as callback functions that can be called from another Node module in order to get some work accomplished.
Closures:
A function defined inside another function has access to all the variables declared in the outer function (outer scope)
The inner function will continue to have access to the variables from the outer scope even after the outer function has returned
Asynchronous Programming
FA Knowledge Base > Course #5 - Server-side Development with NodeJS, Express and MongoDB > image2018-5-19 15:7:43.png
If you are used to the standard way of writing applications, then you are familiar with synchronous computation where you specify a computation as a set of steps to be done one after another. Now, if you organize your computation as follows, we have Computation 1 then followed by a Long running computation, followed by Computation 2, and Computation 3.
So in this arrangement, let's assume that computation 2 is dependent upon the long running computation completing its work, then it makes sense for computation 2 to wait until the long running computation is completed before it gets executed.
Now, we might have another piece of work to be done which is defined by Computation 3. Computation 3 may be in noway dependent upon computation 2, or the long running computation to complete before it is executed. So in this case, if we do synchronous execution of this computation, then computation 3 will get stuck, even though it is no way dependent upon the completion of either computation 2, or the long running computation. So thereby, the amount of work to be done by computation 3, will be delayed because of no reason of it's own, right?
Instead is delayed because of something that precedes it in the sequence of computation. Now, asynchronous computation, we can rearrange this work in such a way that computation 1, when it completes, can spawn off those long running computation to be done behind the scenes independently, and since computation 2 is dependent upon the long running computation to finish, then computation 2 can be executed when the long running computation is finished.
Now, this frees up computation 3 to continue on, right after computation 1 finishes. So this way of arranging, ensures that computation 3 will finish much faster than being stuck behind the long running computation, and computation 2. So this approach of rearranging your work is very useful especially, when you have a long running computation especially, I/O bound computation to be done. So in this case, you can spawn off the I/O bound computation, and when that completes, then whatever needs to be done thereafter, can be sent to it as a Callback. So computation 2 will be turned into a Callback and then given off to the long running computation. So when that completes its work, then it'll call back the function that is enclosed inside the callback. So this is leveraged very effectively by Node.js in rearranging the computation within our Node applications.
Node, Async I/O and Callbacks
FA Knowledge Base > Course #5 - Server-side Development with NodeJS, Express and MongoDB > image2018-5-19 15:31:31.png
 Node.js is organized into a single threaded event loop. This single threaded event loop basically, picks up request as they come in and execute it one after another. Whenever it need to spawn off an I/O request, the I/O request will be spawned off, and any work that needs to be done after the I/O request is completed, will be enclosed inside a Callback.So when the I/O request completes, then it'll put the Callback into the request queue, and the Callback will be handled thereafter, by the event loop. So the event loop is a continuously running loop which basically picks up requests from the request queue, and then services them one at a time. So when you think back about it, you realize that Node.js is a single threaded, but at the same time, it is able to achieve much faster rate of completion of work, simply because of the judicious use of callbacks, and the asynchronous execution of I/O requests, like for file accesses or database, or long running processing that can be done independently behind the scenes.
Event Loop
The event loop is arranged in a sequence of phases.
FA Knowledge Base > Course #5 - Server-side Development with NodeJS, Express and MongoDB > image2018-5-19 15:47:23.png
Objectives and Outcomes
In this exercise, you will learn about callbacks, JavaScript closures and error handling in Node applications. At the end of this exercise, you will be able to:
Using Callbacks in Node applications
Error handling in Node applications
Using Callbacks and Error Handling
Update rectangle.js as shown below:

module.exports = (x,y,callback) => {
    if (x <= 0 || y <= 0)
        setTimeout(() => 
            callback(new Error("Rectangle dimensions should be greater than zero: l = "
                + x + ", and b = " + y), 
            null),
            2000);
    else
        setTimeout(() => 
            callback(null, {
                perimeter: () => (2*(x+y)),
                area:() => (x*y)
            }), 
            2000);
}

Then, update index.js as shown below:

var rect = require('./rectangle');
 
function solveRect(l,b) {
    console.log("Solving for rectangle with l = "
                + l + " and b = " + b);
    rect(l,b, (err,rectangle) => {
        if (err) {
	        console.log("ERROR: ", err.message);
	    }
        else {
            console.log("The area of the rectangle of dimensions l = "
                + l + " and b = " + b + " is " + rectangle.area());
            console.log("The perimeter of the rectangle of dimensions l = "
                + l + " and b = " + b + " is " + rectangle.perimeter());
        }
    });
    console.log("This statement after the call to rect()");
};
 
solveRect(2, 4);
solveRect(3, 5);
solveRect(0, 5);
solveRect(-2, 5);

Run the Node application as before and see the result.
Conclusions
In this exercise, you learnt about using Callbacks and error handling in Node applications. In addition you learnt about using external Node modules.

Node and HTTP
Networking Essentials
Client and Server
Web application is not stand-alone 
Many of them have a "Cloud" backend, Now these days, everything is on the Cloud
You typically have a server frontend that is talking to your angular application, so that is the server logic and behind the scenes the server logic is communicating with a persistent storage like a database where your data is stored and retrieved from. When you enter the networking world, you'll be pretty soon bombarded with 304 little acronyms, things that you thought you knew what they were from normal English or they have an entirely different meaning or purpose when you encounter them in that networking world?

FA Knowledge Base > Course #5 - Server-side Development with NodeJS, Express and MongoDB > image2018-5-20 0:25:9.png
The Network Alphabet Soup
HTTP: the protocol that is used for communicating between the client and server
URL: the HTTP protocol for it to work needs a URL to be supplied to it, the Uniform Resource Locator. This is a string of character separated by slashes, with an HTTP colon or an HTTPs colon attached in front of it.
JSON: JavaScript Object Notation, is one way of encoding data that is being shipped from server side to client side or vice versa
XML: another way of encoding data while it is in transit shipment between the client and server side
SOAP: a protocol that allows communication between distribution entities within their network.
REST: Representation State Transfer, and you will hearing about GET, POST, PUT, and DELETE
Client-Server Communication
Network operations cause unexpected delays or indeterminate amount of delay while the data is being either fetched or uploaded to the server from the client site.
You need to write applications recognizing the asynchronous nature of communication
Data is not instantaneously available then within your client site application, you need to keep the user informed about the fact that something is going on behind the scenes and be able to handle the delays and possibly not being able to obtain the data from the server side.All fail have to be handled on your client side appropriately so that your application will still keep functioning even in the presence of these problems.
Hypertext Transfer Protocol (HTTP)
A client-server communication protocol that is used for encoding the messages that you exchanged between your client application (an angular application example) and a server side
Allows retrieving inter-linked text documents (hypertext) from the server side, increasingly the information being downloaded from the server side is encoded in one of the standard encoding formats like JSON or XML.
World Wide Web
HTTP Verbs (actions):
HEAD, GET, POST, PUT, DELETE, TRACE, OPTIONS, CONNECT
FA Knowledge Base > Course #5 - Server-side Development with NodeJS, Express and MongoDB > image2018-5-20 1:6:6.png
In the HTTP protocol, you are sending GET request from your client application to server. And this is encode in the form of an HTTP request message. The request message typically carries a URL in the request message indicating what is it that you want the server side to send you. And this is typically a GET message if you want data to be downloaded from server side. You will also specify which particular server you are communicating with. 
When server receives your request, the server will retrieve the data from its data storage, typically a database on the server side, and then package this data in an appropriate format and send the data back to you on your client side. If you are obtaining standard HTML, CSS, and JavaScript code from the server side, then your browser is able to render this. But with applications like Angular, you are primarily connecting to the server and then retrieving data in the form of either JSON or XML most of the time. Except for the initial download of all the resources that are required for your Angular application to be executed within your browser. 
HTTP Request Message
FA Knowledge Base > Course #5 - Server-side Development with NodeJS, Express and MongoDB > image2018-5-20 1:15:56.png
So the HTTP application requires messages to be sent between the client and the server. A request message is typically sent from the client to server and the request message consists of a request line plus a bunch of headers, where you supply additional information to qualify the request.  The request line and headers are separated from the body of the request message by one blank line. The body of the message may contain additional data especially if your client is sending data over to the server side. For example when you submit a form, the information within the form is encoded into a JSON format and then sent over to the server side from the client side. So that will be done using either a POST or a PUT message.
FA Knowledge Base > Course #5 - Server-side Development with NodeJS, Express and MongoDB > image2018-5-22 8:20:25.png
Looking at the little more details of the HTTP request message, the typical request message in the request line will contain the method which is either GET, PUT, POST, DELETE or some of the other verbs that you have seen earlier, and then followed by the URL and the version of the HTTP protocol that you're using for communicating from the client to the server side. 
The header field usually contains a header field name, colon, and the value for that header field. And the body contents, as I mentioned, could be encoded in either JSON or XML format.
Here is an example of  a typical HTTP request message that may be sent to the server from the client. 

In this particular request message, we are asking the server to retain the index.html page from the server side to the client side so that it can be rendered in the browser on the client side. A request like this would typically have an empty body in the request message. Most of the information will be encoded in the request line plus the headers of the request message.

 FA Knowledge Base > Course #5 - Server-side Development with NodeJS, Express and MongoDB > image2018-5-20 1:22:49.png
HTTP Response Message
The server will process the request and then send back a reply to the client side. The reply message is organized into again, three parts, a status line where some information about how the request has been processed and what is being sent back to the client is stored, the headers will contain additional details of what is contained in the response message and then followed by a blank line, and then the actual body of the message

FA Knowledge Base > Course #5 - Server-side Development with NodeJS, Express and MongoDB > image2018-5-22 8:27:15.png
An example of what would be typically contained in an HTTP response message.
FA Knowledge Base > Course #5 - Server-side Development with NodeJS, Express and MongoDB > image2018-5-22 8:29:49.png
In this case, this response message is coming back with a 200, which is status code of the message. If you see a 200 in the request line as status code, it means that your request is successful and the server is able to return the data that you have requested from the server side. And then the header will contain additional directions to the client side including information about how the actual body of message is encoded. Then the body may contain, if you have requested the index.html page, the body of the message will contain the HTML code for the index.html page as you see in this example here.
HTTP Response Codes (Main ones)
Code	Meaning	Description
200	OK	Your request was successful and the server is able to return the data that you have requested from the server side
201	Created	When you try to create an object on the server side it has been successfully created
301	Moved Permanently	whatever you requesting has moved permanently to a new location and the URL of the new location of that resource will be returned to your client side
304	Not Modified	
400	Bad Request	
401	Unauthorized	
403	Forbidden	
404	Not Found	something that you often encounter when you request for something that doesn't exist on the server side.
500	Internal Server Error	the server is just giving up, it is unable to process your request and sends back an internal server error.
505	HTTP Version Not supported	
HTTP Response
Server may send back data in a specific format:
eXtensible Markup Language (XML)
javascript Object Notation (JSON)
JavaScript Object Notation (JSON)
Most client side applications including mobile applications these days typically communicate with the server and the data exchange format is JSON by default in most cases.
http://www.json.org
Lightweight data interchange format
Language independent*
Self-describing and easy to understand, it is very easily maps into a JavaScript object.
data structured as:
A collection of name/value pairs
Ordered list of values
{
	"promotions":{
		"id":0,
		"name":"Weekend Grand Buffet",
		"image":"images/buffet.png",
		"label":"New",
		"price":"19.99",
		"description":"Featuring mouthwatering combinations..."
	}
}
Node HTTP Module
Core network module supporting a high-performance foundation for a HTTP stack
Using the module:
const http = require('http');
Create a server
const server = http.createServer(function(req, res){...});
Start the server
server.listen(port, ...);
Incoming request message information available through the first parameter "req"
req.headers, req.body, ...
Response message is constructed on the second parameter "res"
res.setHeader("Content-Type", "text/html");
res.statusCode = 200;
res.write('Hello World!');
res.end('<html><body><h1>Hello World</h1></body></html>');
Node path Module
The path module enables us to specify the path to a file and then examine whether the file exist on examine more details about a file (extension, name, ..)
Using path Module
const path = require('path');
Some example path methods:
path.resolve('./public' + fileUrl); /*convert a relative path into an absolute path that the entire path to the file*/
path.extname(filePath); /*check the extension name for a file*/
Node fs Module
enable to read and write files that exist in the local file system on the computer
Use fs module in your application
const fs = require('fs');
Some example fs methods:
fs.exists(filePath, function(exist){...}); /*check whether the file exist in the local file system on the computer*/
fs.createReadStream(filePath).pipe(res); /* read from the file by creating a read stream given the file path. The file will be read in from a file given by the filePath and then the contents will be put into the body of the response message by calling a chained function*/

Objectives and Outcomes
In this exercise, you will explore three core Node modules: HTTP, fs and path. At the end of this exercise, you will be able to:
Implement a simple HTTP Server
Implement a server that returns html files from a folder
A Simple HTTP Server
Create a folder named node-http in the NodeJS folder and move into the folder.
In the node-http folder, create a subfolder named public.
At the prompt, type the following to initialize a package.json file in the node-examples folder:
npm init
Accept the standard defaults suggested until you end up with a package.json file containing the following:
{
  "name": "node-http",
  "version": "1.0.0",
  "description": "Node HTTP Module Example",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "node index"
  },
  "author": "Jogesh Muppala",
  "license": "ISC"
}
Create a file named index.js and add the following code to it:
const http = require('http');
const hostname = 'localhost';
const port = 3000;
const server = http.createServer((req, res) => {
    console.log(req.headers);
    res.statusCode = 200;
    res.setHeader('Content-Type', 'text/html');
    res.end('<html><body><h1>Hello, World!</h1></body></html>');
})
server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`);
});
Start the server by typing the following at the prompt:
npm start
Then you can type http://localhost:3000 in your browser address bar and see the result.
You can also use postman chrome extension to send requests to the server and see the response. Alternately, you can download the stand-alone Postman tool from http://getpostman.com and install it on your computer.
Initialize a Git repository, check in the files and do a Git commit with the message "Node HTTP Example 1".
Serving HTML Files
In the public folder, create a file named index.html and add the following code to it:
<html>
<title>This is index.html</title>
<body>
<h1>Index.html</h1>
<p>This is the contents of this file</p>
</body>
</html>

Similarly create an aboutus.html file and add the following code to it:
<html>
<title>This is aboutus.html</title>
<body>
<h1>Aboutus.html</h1>
<p>This is the contents of the aboutus.html file</p>
</body>
</html>
Then update index.js as follows:
. . .
const fs = require('fs');
const path = require('path');
. . .
const server = http.createServer((req, res) => {
  console.log('Request for ' + req.url + ' by method ' + req.method);
  if (req.method == 'GET') {
    var fileUrl;
    if (req.url == '/') fileUrl = '/index.html';
    else fileUrl = req.url;
    var filePath = path.resolve('./public'+fileUrl);
    const fileExt = path.extname(filePath);
    if (fileExt == '.html') {
      fs.exists(filePath, (exists) => {
        if (!exists) {
          res.statusCode = 404;
          res.setHeader('Content-Type', 'text/html');
          res.end('<html><body><h1>Error 404: ' + fileUrl + 
                      ' not found</h1></body></html>');
          return;
        }
        res.statusCode = 200;
        res.setHeader('Content-Type', 'text/html');
        fs.createReadStream(filePath).pipe(res);
      });
    }
    else {
      res.statusCode = 404;
      res.setHeader('Content-Type', 'text/html');
      res.end('<html><body><h1>Error 404: ' + fileUrl + 
              ' not a HTML file</h1></body></html>');
    }
  }
  else {
      res.statusCode = 404;
      res.setHeader('Content-Type', 'text/html');
      res.end('<html><body><h1>Error 404: ' + req.method + 
              ' not supported</h1></body></html>');
  }
})
. . .

Start the server, and send various requests to it and see the corresponding responses.
Do a Git commit with the message "Node HTTP Example 2".
Conclusions
In this exercise you learnt about using the Node HTTP module to implement a HTTP server.

Task 1: Update dishRouter.js to implement the REST API support for:
– http://localhost:3000/dishes/:dishId
Task 2: Implement promoRouter.js that implements the router for:
– http://localhost:3000/promotions
– http://localhost:3000/promotions/:promoId
• Task 3: Implement leaderRouter.js that implements the router for:
– http://localhost:3000/leaders
– http://localhost:3000/leaders/:leaderId

Express Framework
Introduction to Express
What is Express
Express: Fast, unopinionated, minimalist web framework for Node.js (from expressjs.com)
Web application framework that provides a robust set of feature
Many third-party middleware to extend functionality
Installing Express:
In your project folder do: npm install express --save
Express Middleware
Middleware provide a lot of plug-in functionality that can e used within your express application
Example: morgan for loggin
var morgan = require('morgan');
app.use(morgan('dev'));
Serving static web resources:
app.use(express.static(__dirname + '/public'));
Note: __filename and __dirname give your the full path to the file and directory for the current module
A Brief Tour of a Node Module
Examine package.json file
Semantic Versioning
<Major Version>.<Minor Version>.<Patch>
Major Version: introduce breaking changes. If you are installing a newer version of a package, it may not be completely backward compatible with the previous version. It may introduce breaking changes, whereby you may need to go back and fix the code that you might have written in an earlier version of your project.
Minor version: introduces some minor changes to your package and may not be breaking changes.
Patch: would be a bug fix that is ofthen issued when a small bug is discovered. So patches usually do not lead to any breaking changes. And so you can easily use a higher patch version of a particular package that you are using within your Node application.
npm install can specify the acceptable package version:
Exact: npm install express@4.0.0
Patch acceptable: npm install express@"~4.0.0"
Minor version acceptable: npm install express@"^4.0.0"
In this exercise, you will make use of the Express framework to implement similar functionality as implemented by the HTTP module based servers in the previous exercise. At the end of this exercise, you will be able to:
Implement a simple web server using Express framework
Implement a web server that serves static content
A Simple Server using Express
Create a folder named node-express in the NodeJS folder and move to that folder.
Copy the public folder from node-http to this folder.
At the prompt, type the following to initialize a package.json file in the node-express folder:
npm init
Accept the standard defaults suggested until you end up with a package.json file containing the following:
{
  "name": "node-express",
  "version": "1.0.0",
  "description": "Node Express Examples",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "node index"
  },
  "author": "Jogesh Muppala",
  "license": "ISC"
}
Then, install the Express framework in the folder by typing the following at the prompt:
npm install express --save
Create a file named .gitignore and add the following to it:
node_modules
Create a file named index.js and add the following code to it:
const express = require('express'),
     http = require('http');
const hostname = 'localhost';
const port = 3000;
const app = express();
app.use((req, res, next) => {
  console.log(req.headers);
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/html');
  res.end('<html><body><h1>This is an Express Server</h1></body></html>');
});
const server = http.createServer(app);
server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`);
});
Start the server by typing the following at the prompt, and then interact with the server:
npm start
Initialize a Git repository, add the files and do a Git commit with the message "Express Example".
Serving Static Files
Install morgan by typing the following at the prompt. Morgan is used for logging purposes:
npm install morgan --save
Update index.js as follows:
. . .
const morgan = require('morgan');
. . .
app.use(morgan('dev'));
app.use(express.static(__dirname + '/public'));
. . .
Start the server and interact with it and observe the behavior.
Conclusions
In this exercise you learnt to use the Express framework to design and implement a web server.

Brief Representational State Transfer (REST)
Web Services
A system designed to support interoperability of systems connected over a network 
Service oriented architecture (SOA)
A standardized way of integrating web-based applications using open standards operating over the internet
Two common approaches used in practice:
SOAP (Simple Object Access Protocol) based services
Uses WSDL (Web Services Description Language) for specifying how the two endpoints communicate with each other
XML based
REST (Representational State Transfer)
Use Web standards
Exchange of data using either XML or JSON
simpler compared to SOAP, WSDL, etc.
Representational State Transfer (REST)
A style of software architecture for distributed hypermedia systems such as the World Wide Web
Introduced in the doctoral dissertation of Roy Fielding
One of the principal authors of the HTTP specification
A collection of network architecture principles which outline how resources are defined and addressed
Four basic design principles:
Use HTTP methods explicitly
Be stateless
Expose directory structure-like URIs
Transfer using XML, JavaScript Object Notation (JSON), or both
REST and HTTP
The motivation of REST was to capture the characteristics of the Web that made the web successful
URI (Uniform Resource Indicator) Addressable resource
HTTP Protocol
Make a Request - Receive Response - Display Response
Exploits the use of the HTTP protocol beyond HTTP POST and HTTP GET
HTTP PUT, HTTP DELETE
Preserve Idempotence
Resources
The key abstraction of information in REST is a resource
A resource is a conceptual mapping to a set of entities
Any information that can be named can be a resource: a document or image, a temporal service (e.g. "today's weather in Hong Kong"), a collection of other resources, a non-virtual object (e.g. a person), and so on
represented with a global identifier (URI in HTTP)
http://www.conFusion.food/dishes/123
Naming Resources
REST uses URI to identify resources
http://www.conFusion.food/dishes/
http://www.conFusion.food/dishes/123
http://www.conFusion.food/promotions/
As you traverse the path from more generic to more specific, you are navigating the data
Directory structure to identify resources
Verbs
Represent the actions to be performed on resources
Corresponding to the CRUD operations
HTTP GET  -> READ
HTTP POST -> CREATE
HTTP PUT -> UPDATE
HTTP DELETE -> DELETE
Representations
How data is represented or returned to the client for presentation
Two main formats:
JavaScript Object Notation (JSON)
XML
It is common to have multiple representations of the same data 
Client can request the data in a specific format if supported
Stateless Server
Server side should not track the client state
Every request is a new request from the client
Client side should track its own state
E.g., using cookies, client side database
Every request must include sufficient information for server to serve up the requested information
Client-side MVC setup
Express Router
Express Application Routes
We examined REST in the previous lecture
Identify an end point with a URI
Apply the verb on the URI
Express supports this through app.all, app.get, app.post, app.put, app.delete methods
Application Routers
app.all('/dishes', function(req,res,next){...}); // whatever is specifies an operation that needs to be done on all the various verbs
app.get('/dishes', function(req,res,next){...});
app.post('/dishes', function(req,res,next){...});
app.put('/dishes', function(req,res,next){...});
app.delete('/dishes', function(req,res,next){...});
Routes with Parameter
app.get('/dishes/:dishId', (req,res,next) => {
	res.end('Will send details of the dish:' + req.parms.dishId + ' to you!')
});
Body Parser
Middleware to parse the body of the message
Using Body Parser:
var bodyParser = require('body-parser');
app.use(bodyParser.json()); // parse only data that is in JSON format that is enclosed in the body of that request message.
Parses the body of the message and populates the req.body property
Express Router
Express Router creates a mini-Express application:
var dishRouter = express.Router();
disRouter.use(bodyParser.json());
 
disRouter.router('/')
.all(...);
.get(...);
...
One advantage of using Express router is that if you say the router.Route and then specify the endpoint, that endpoint will be applied to all the methods and all the various GET, PUT, POST, and DELETE verb-related methods can all be chaned together into the route in defining the code for out application
Objectives and Outcomes
In this exercise, you will develop a web server that exports a REST API. You will use the Express framework, and the Express router to implement the server. At the end of this exercise, you will be able to:
Use application routes in the Express framework to support REST API
Use the Express Router in Express framework to support REST API
Setting up a REST API
You will continue in the node-express folder and modify the server in this exercise.
Install body-parser by typing the following at the command prompt:
 npm install body-parser --save
Update index.js as shown below:
. . .
const bodyParser = require('body-parser');
. . .
app.use(bodyParser.json());
app.all('/dishes', (req,res,next) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  next();
});
app.get('/dishes', (req,res,next) => {
    res.end('Will send all the dishes to you!');
});
app.post('/dishes', (req, res, next) => {
 res.end('Will add the dish: ' + req.body.name + ' with details: ' + req.body.description);
});
app.put('/dishes', (req, res, next) => {
  res.statusCode = 403;
  res.end('PUT operation not supported on /dishes');
});
 
app.delete('/dishes', (req, res, next) => {
    res.end('Deleting all dishes');
});
app.get('/dishes/:dishId', (req,res,next) => {
    res.end('Will send details of the dish: ' + req.params.dishId +' to you!');
});
app.post('/dishes/:dishId', (req, res, next) => {
  res.statusCode = 403;
  res.end('POST operation not supported on /dishes/'+ req.params.dishId);
});
app.put('/dishes/:dishId', (req, res, next) => {
  res.write('Updating the dish: ' + req.params.dishId + '\n');
  res.end('Will update the dish: ' + req.body.name + 
        ' with details: ' + req.body.description);
});
app.delete('/dishes/:dishId', (req, res, next) => {
    res.end('Deleting dish: ' + req.params.dishId);
});
. . .
Start the server and interact with it from the browser/postman.
Using Express Router
Create a new folder named routes in the node-express folder.
Create a new file named dishRouter.js in the routes folder and add the following code to it:
const express = require('express');
const bodyParser = require('body-parser');
const dishRouter = express.Router();
dishRouter.use(bodyParser.json());
dishRouter.route('/')
.all((req,res,next) => {
    res.statusCode = 200;
    res.setHeader('Content-Type', 'text/plain');
    next();
})
.get((req,res,next) => {
    res.end('Will send all the dishes to you!');
})
.post((req, res, next) => {
    res.end('Will add the dish: ' + req.body.name + ' with details: ' + req.body.description);
})
.put((req, res, next) => {
    res.statusCode = 403;
    res.end('PUT operation not supported on /dishes');
})
.delete((req, res, next) => {
    res.end('Deleting all dishes');
});
module.exports = dishRouter;
Update index.js as follows:
. . .

const dishRouter = require('./routes/dishRouter');
app.use('/dishes', dishRouter);
. . .
Start the server and interact with it and see the result.
Conclusions
In this exercise, you used the Express framework and Express router to build a server supporting a REST API.

Express Generator
Quick scaffolding tool to generate an Express application skeleton
Installing Express generator
npm install express-generator -g
Generating an Express application
express <App Name>
Generates a folder under the current folder with the name <App name>
Various options available
Then, move to the folder and install the node modules:
npm install
Generated Application
FA Knowledge Base > Course #5 - Server-side Development with NodeJS, Express and MongoDB > image2018-5-29 14:44:26.png
app.js: stating application
package.json
public: static resources
routes: application routes
views: template engine templates
Objectives and Outcomes
In this exercise, you will use the Express generator to scaffold out an Express application. Thereafter you will modify the application to support REST API making use of the Node modules that you developed as part of the first assignment. At the end of this exercise, you will be able to:
Generating an Express application using the express-generator
Modify the Express application to support the REST API by adding routes
Installing express-generator
Install express-generator by typing the following at the prompt:
npm install express-generator -g
Use sudo if you are using an OSX or Linux machine.
Note: You may need to restart your terminal/cmd window in order for the express command to be available at the prompt.
Scaffolding an Express Application
To scaffold out an Express application, type the following at the prompt:
     express conFusionServer
Next, move to the conFusionServer folder. Type the following at the command prompt to install all the Node modules
     npm install
You can start the Express server by typing the following at the prompt:
     npm start
Add a file named .gitignore to the project folder and type the following into the file:
node_modules
Initialize a Git repository and do a Git commit with the message "Express Generator".
Implementing a REST API
Now, copy the dishRouter.js, promoRouter.js and leaderRouter.js from your first assignment (node-express/routes folder) to the routes folder within the Express application that you just scaffolded out.
Furthermore, copy the index.html and aboutus.html file from the node-express/public folder to the public folder in your new project.
Then, open the app.js file and then update the code in there as follows:
. . .
var dishRouter = require('./routes/dishRouter');
var promoRouter = require('./routes/promoRouter');
var leaderRouter = require('./routes/leaderRouter');
. . .
app.use('/dishes',dishRouter);
app.use('/promotions',promoRouter);
app.use('/leaders',leaderRouter);
. . .
Save the changes and run the server. You can then test the server by sending requests and observing the behavior.
Conclusions
In this exercise, you learnt to scaffold out an Express application using the express-generator. Thereafter you were able to build a REST API server.

MongoDB
Introduction to MongoDB
Databases
Databases are used to store structured information 
Databases support various operations on the data
Query
Insert
Update
Delete
NoSQL Databases
SQL (structured query language) based relational databases have been very popular means of storing data
NoQL databases are increasingly becoming popular to address some challenges encountered with SQL databases
Four broad categories:
Document databases (e.g., MongoDB)
Key-value databases (e.g., Redis)
Column-family databases (e.g., Cassandra)
Graph databases (e.g., neo4J)
Document Databases
Document: A self-contained piece of information
E.g., a JSON document: 
{"name":"Uthpizza", "description":"A unique combination..."}
Collection: collection of documents
Database: A set of collections
Why NoSQL
Scalability
Availability & Consistency (typically SQL databases find it very difficult to meet both the requirements simultaneously. So that is a trade off between availability and consistency. The NoSQL databases had been lot more successful at meeting both the requirements simultaneously)
Partition tolerance (When you use an SQL database, there is a need for matching the records in your SQL database back to objects in your native language like Java or JavaScript and so on. So this is need for object relation mapping and this is where intermediate gateway needs to fill in this requirement. With NoSQL database like a document based database storing data in the form of JSON, the mapping becomes quite straightforward and that is one of the reasons why NoSQL databases have been very popular in the web development area.)
Ease of deployment
No object-relation mapping required
MongoDB
Document Database
Server can support multiple databases
A database consists of a set of collections
A collection is set of documents
Document is effectively a JSON document with some additional features
MongoDB Format
Mongo stores the documents in BSON (Binary JSON) format
Supports length prefix on each value 
Easy to skip over a field
Information about the type of a field value
Additional primitives types not supported by raw JSON like UTC date time, raw binary, and ObjectId
MongoDB ObjectId
Every document in Mongo must have an "_id" field that is unique for each document, an "_id" field which acts as the primary key for the document
The ID field itself can be used in many formats and one particular format that MongoDB automatically assigned in case you don't choose to use your own ID field is the ObjectId that is created by default by Mongo when you insert a document
{
	"_id":ObjectId("56ce74c0b02806eff4558f1f"),
	"name":"Uthapizza",
	"description":"Test"
}
ObjectId is a 12 byte fields:
FA Knowledge Base > Course #5 - Server-side Development with NodeJS, Express and MongoDB > image2018-5-29 15:24:27.png
id.getTimestamp() returns the timestamp in ISO Date format
Objectives and Outcomes
In this exercise you will download and install MongoDB on your computer. You will then start a MongoDB server and interact with it using the Mongo REPL shell. At the end of this exercise, you will be able to:
Download and Installing MongoDB
Start the server and interact with it using the Mongo REPL shell
Downloading and Installing MongoDB
Go to http://www.mongodb.org, then download and install MongoDB as per the instructions given there.
Create a folder named mongodb on your computer and create a subfolder under it named data.
Move to the mongodb folder and then start the MongoDB server by typing the following at the prompt:
     mongod --dbpath=data
Open another command window and then type the following at the command prompt to start the mongo REPL shell:
     mongo
The Mongo REPL shell will start running and give you a prompt to issue commands to the MongoDB server. At the Mongo REPL prompt, type the following commands one by one and see the resulting behavior:
     db
     use conFusion
     db
     db.help()
You will now create a collection named dishes, and insert a new dish document in the collection:
     db.dishes.insert({ name: "Uthappizza", description: "Test" });
Then to print out the dishes in the collection, type:
     db.dishes.find().pretty();
Note the "_id" assigned to the dish.
Next, we will learn the information encoded into the ObjectId by typing the following at the prompt:
     var id = new ObjectId();
     id.getTimestamp();
Type "exit" at the REPL prompt to exit the Mongo REPL.
Conclusions
In this exercise, you learnt to download and install MongoDB. Then you started the MongoDB server and interacted with it using the Mongo REPL shell.

Node and MongoDB
Node MongoDB Driver
Provides a high-level API for a Node application to interact with the MongoDB Server
Installation:
npm install mongodb --save
The Node MongoDB driver supports several operations that can be performed from a Node application:
Connecting to a MongoDB
Inserting, deleting, updating and querying documents
Supports both callback based and promise based interactions
Callback Hell and Promises
Callback hell
Heavily nested callback code
Results from our tendency to write code top to bottom
Pyramid of doom
Can use promises to tame it
Tries to preserve the top-down appearance of the code
Promise
Promise is a mechanism that supports asynchronous computation
Proxy for a value not necessarily known when the promise is create
It represents a value that may be available now, or in the future, or never
FA Knowledge Base > Course #5 - Server-side Development with NodeJS, Express and MongoDB > image2018-5-29 16:5:17.png
Why Promises?
Solves the callback hell problem
Promises can be chained
Can immediately return:
Promise.resolve(result)
Promise.reject(error)
Consuming Promises
Consumers of promise are notified of the fulfillment or rejection of the promise
Register the callbacks to handle fulfillment and rejection with the .then()
can be chained
Use .catch() for handling errors
promise
	.then(() => {})
	.catch(() => {});

Objectives and Outcomes
In this exercise you will install the Node MongoDB driver module and configure your Node application to communicate with the MongoDB server. At the end of this exercise, you will be able to:
Install and use the Node MongoDB driver
Interact with the MongoDB database from a Node application
Installing the Node MongoDB Driver Module
Create a new folder named node-mongo and move into the folder.
At the prompt, type the following to initialize a package.json file in the node-mongo folder:
npm init
Accept the standard defaults suggested until you end up with a package.json file containing the following:
{
  "name": "node-mongo",
  "version": "1.0.0",
  "description": "Node MongoDB Example",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "node index"
  },
  "author": "Jogesh Muppala",
  "license": "ISC"
}
Install the Node MongoDB driver and the Assert module by typing the following at the prompt:
     npm install mongodb --save
     npm install assert --save
A Simple Node-MongoDB Application
Create a new file named index.js and add the following code to it:
const MongoClient = require('mongodb').MongoClient;
const assert = require('assert');
const url = 'mongodb://localhost:27017/conFusion';
MongoClient.connect(url, (err, db) => {
    assert.equal(err,null);
    console.log('Connected correctly to server');
    const collection = db.collection("dishes");
    collection.insertOne({"name": "Uthappizza", "description": "test"},
    (err, result) => {
        assert.equal(err,null);
        console.log("After Insert:\n");
        console.log(result.ops);
        collection.find({}).toArray((err, docs) => {
            assert.equal(err,null);
            
            console.log("Found:\n");
            console.log(docs);
            db.dropCollection("dishes", (err, result) => {
                assert.equal(err,null);
                db.close();
            });
        });
    });
});
Make sure that your MongoDB server is up and running
Type the following at the prompt to start the server and see the result.
npm start
Conclusions
In this exercise you installed the Node MongoDB driver and used it to communicate with the MongoDB server from a Node application.


Objectives and Outcomes
In this exercise you will continue to explore communicating from your Node application to the MongoDB server. At the end of this exercise you will be able to:
Develop a Node module containing some common MongoDB operations
Use the Node module in your application and communicate with the MongoDB server
Implementing a Node Module of Database Operations
Create a new file named operations.js that contains a few MongoDB operations and add the following code:
const assert = require('assert');
exports.insertDocument = (db, document, collection, callback) => {
    const coll = db.collection(collection);
    coll.insert(document, (err, result) => {
        assert.equal(err, null);
        console.log("Inserted " + result.result.n +
            " documents into the collection " + collection);
        callback(result);
    });
};
exports.findDocuments = (db, collection, callback) => {
    const coll = db.collection(collection);
    coll.find({}).toArray((err, docs) => {
        assert.equal(err, null);
        callback(docs);        
    });
};
exports.removeDocument = (db, document, collection, callback) => {
    const coll = db.collection(collection);
    coll.deleteOne(document, (err, result) => {
        assert.equal(err, null);
        console.log("Removed the document ", document);
        callback(result);        
    });
};
exports.updateDocument = (db, document, update, collection, callback) => {
    const coll = db.collection(collection);
    coll.updateOne(document, { $set: update }, null, (err, result) => {
        assert.equal(err, null);
        console.log("Updated the document with ", update);
        callback(result);        
    });
};
Using the Node Module for Database Operations
Update the file named index.js as follows:
. . .
const dboper = require('./operations');
. . .
    dboper.insertDocument(db, { name: "Vadonut", description: "Test"},
        "dishes", (result) => {
            console.log("Insert Document:\n", result.ops);
            dboper.findDocuments(db, "dishes", (docs) => {
                console.log("Found Documents:\n", docs);
                dboper.updateDocument(db, { name: "Vadonut" },
                    { description: "Updated Test" }, "dishes",
                    (result) => {
                        console.log("Updated Document:\n", result.result);
                        dboper.findDocuments(db, "dishes", (docs) => {
                            console.log("Found Updated Documents:\n", docs);
                            
                            db.dropCollection("dishes", (result) => {
                                console.log("Dropped Collection: ", result);
                                db.close();
                            });
                        });
                    });
            });
    });
    
. . .
Run the server by typing the following at the prompt and observe the results:
  npm start
Conclusions
In this exercise you created a Node module to package some database operations, and then used the module to interact with the MongoDB server.

Objectives and Outcomes
In this exercise you will learn to use promise support to update the Node application to avoid callback hell. At the end of this exercise you will be able to:
Avoid callback hell by using promises
Using Promises
Update operations.js as follows:
const assert = require('assert');
exports.insertDocument = (db, document, collection, callback) => {
    const coll = db.collection(collection);
    return coll.insert(document);
};
exports.findDocuments = (db, collection, callback) => {
    const coll = db.collection(collection);
    return coll.find({}).toArray();
};
exports.removeDocument = (db, document, collection, callback) => {
    const coll = db.collection(collection);
    return coll.deleteOne(document);
};
exports.updateDocument = (db, document, update, collection, callback) => {
    const coll = db.collection(collection);
    return coll.updateOne(document, { $set: update }, null);
};

Next open index.js and update it as follows:
. . .
MongoClient.connect(url).then((db) => {
    console.log('Connected correctly to server');
    dboper.insertDocument(db, { name: "Vadonut", description: "Test"},
        "dishes")
        .then((result) => {
            console.log("Insert Document:\n", result.ops);
            return dboper.findDocuments(db, "dishes");
        })
        .then((docs) => {
            console.log("Found Documents:\n", docs);
            return dboper.updateDocument(db, { name: "Vadonut" },
                    { description: "Updated Test" }, "dishes");
        })
        .then((result) => {
            console.log("Updated Document:\n", result.result);
            return dboper.findDocuments(db, "dishes");
        })
        .then((docs) => {
            console.log("Found Updated Documents:\n", docs);
                            
            return db.dropCollection("dishes");
        })
        .then((result) => {
            console.log("Dropped Collection: ", result);
            return db.close();
        })
        .catch((err) => console.log(err));
})
.catch((err) => console.log(err));
Run the node application and see the result
Conclusions
In this exercise you learnt to use promises in a Node application and avoid callback hell.

Mongoose ODM
MongoDB
MongDB stores data in the form of documents
No structure imposed on the document
Any document can be stored in any collection
Relies on developer's discipline to maintain the structure of the documents
Mongoose
Mongoose ODM
Object Data Model
Object Document Mapping
Object relational mapping (ORM)
Adds structure to MongoDB documents through schema
Mongoose Schema
Promises and Bluebird
Mongoose allows you to plugin third-party promise library
Bluebird is a popular promise library
Pragmatic, full-featured, easy to debug, spec compatible with native promises
Can convert a promise-unaware API to a promise returning API
Objectives and Outcomes
In this exercise you will explore the Mongoose ODM and learn about creating schemas and interacting with the MongoDB database using Mongoose methods. At the end of this exercise, you will be able to:
Install Mongoose ODM and connect to a MongoDB Server
Create Mongoose Schemas
Perform Database operations with Mongoose methods
Installing Mongoose
Create a folder named node-mongoose and move into the folder.
At the prompt, type the following to initialize a package.json file in the node-mongoose folder:
  npm init
Accept the standard defaults suggested until you end up with a package.json file containing the following:
{
  "name": "node-mongoose",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "node index"
  },
  "author": "Jogesh Muppala",
  "license": "ISC"
}
In this folder, install Mongoose and Bluebird by typing the following at the prompt:
     npm install mongoose --save
     npm install bluebird --save
Implementing a Node Application
Create a sub-folder named models in the node-mongoose folder. Move to this folder.
Create a file named dishes.js and add the following code to create a Mongoose schema:
const mongoose = require('mongoose');
const Schema = mongoose.Schema;
const dishSchema = new Schema({
    name: {
        type: String,
        required: true,
        unique: true
    },
    description: {
        type: String,
        required: true
    }
},{
    timestamps: true
});
var Dishes = mongoose.model('Dish', dishSchema);
module.exports = Dishes;
Move to the node-mongoose folder and create a file named index.js and add the following code:
const mongoose = require('mongoose');
mongoose.Promise = require('bluebird');
const Dishes = require('./models/dishes');
const url = 'mongodb://localhost:27017/conFusion';
const connect = mongoose.connect(url, {
    useMongoClient: true
});
connect.then((db) => {
    console.log('Connected correctly to server');
    var newDish = Dishes({
        name: 'Uthappizza',
        description: 'test'
    });
    newDish.save()
        .then((dish) => {
            console.log(dish);
            return Dishes.find({}).exec();
        })
        .then((dishes) => {
            console.log(dishes);
            return db.collection('dishes').drop();
        })
        .then(() => {
            return db.close();
        })
        .catch((err) => {
            console.log(err);
        });
});
Make sure that your MongoDB server is up and running. Then at the terminal prompt type the following to start the server and see the result:
  npm start
Conclusions
In this exercise you learnt about the Mongoose module and used it to create schemas and interact with the MongoDB server.


Objectives and Outcomes
In this exercise you will continue to explore the Mongoose ODM and learn about creating schemas and interacting with the MongoDB database using Mongoose methods. At the end of this exercise, you will be able to:
Perform Database operations with Mongoose methods
Mongoose Operations
Now, update index.js as follows:
. . .
    
    Dishes.create({
        name: 'Uthapizza',
        description: 'Test'
    })
    .then((dish) => {
        console.log(dish);
        
        return Dishes.findByIdAndUpdate(dish._id, {
                $set: {
                    description: 'Updated Test'
                }
            }, {
                new: true
            })
            .exec();
    })
    .then((dish) => {
        console.log(dish);
        return db.collection('dishes').drop();
    })
    .then(() => {
        return db.close();        
    })
    .catch((err) => {
    });
    
. . .
Run this server on the console and see the result.
Adding Sub-documents to a Document
Update dishes.js in the models folder as follows:
. . .
var commentSchema = new Schema({
    rating:  {
        type: Number,
        min: 1,
        max: 5,
        required: true
    },
    comment:  {
        type: String,
        required: true
    },
    author:  {
        type: String,
        required: true
    }
}, {
    timestamps: true
});
var dishSchema = new Schema({
    name: {
        type: String,
        required: true,
        unique: true
    },
    description: {
        type: String,
        required: true
    },
    comments:[commentSchema]
}, {
    timestamps: true
});
. . .
Update index.js as follows:
. . .
    Dishes.create({
        name: 'Uthappizza',
        description: 'test'
    })
    .then((dish) => {
        console.log(dish);
        return Dishes.findByIdAndUpdate(dish._id, {
            $set: { description: 'Updated test'}
        },{ 
            new: true 
        })
        .exec();
    })
    .then((dish) => {
        console.log(dish);
        dish.comments.push({
            rating: 5,
            comment: 'I\'m getting a sinking feeling!',
            author: 'Leonardo di Carpaccio'
        });
        return dish.save();
    })
    .then((dish) => {
        console.log(dish);
        return db.collection('dishes').drop();
    })
    .then(() => {
        return db.close();
    })
    .catch((err) => {
        console.log(err);
    });
    
. . .
Run the server and observe the result.
Conclusions
In this exercise you learnt further about the Mongoose module and used it to create embedded schemas for sub-documents.

REST API with Express, MongoDB and Mongoose
Objectives and Outcomes
In this exercise, you will integrate the REST API server based on the Express framework that you implemented earlier, together with the Mongoose schema and models to create a full-fledged REST API server. At the end of this exercise, you will be able to:
Develop a full-fledged REST API server with Express, MongoDB and Mongoose
Serve up various REST API end points together with interaction with the MongoDB server.
Exercise Resources
db.json
Update the Express Application
Go to the conFusionServer folder where you had developed the REST API server using Express generator.
Copy the models folder from the node-mongoose folder to the conFusionServer folder.
Then install bluebird, mongoose and mongoose-currency Node modules by typing the following at the prompt:
     npm install bluebird mongoose mongoose-currency --save
Open app.js file and add in the code to connect to the MongoDB server as follows:
. . .
const mongoose = require('mongoose');
mongoose.Promise = require('bluebird');
const Dishes = require('./models/dishes');
// Connection URL
const url = 'mongodb://localhost:27017/conFusion';
const connect = mongoose.connect(url, {
    useMongoClient: true,
    /* other options */
  });
connect.then((db) => {
    console.log("Connected correctly to server");
}, (err) => { console.log(err); });
. . .
Next open dishes.js in the models folder and update it as follows:
. . .
require('mongoose-currency').loadType(mongoose);
var Currency = mongoose.Types.Currency;
. . .
var dishSchema = new Schema({
    name: {
        type: String,
        required: true,
        unique: true
    },
    description: {
        type: String,
        required: true
    },
    image: {
        type: String,
        required: true
    },
    category: {
        type: String,
        required: true
    },
    label: {
        type: String,
        default: ''
    },
    price: {
        type: Currency,
        required: true,
        min: 0
    },
    featured: {
        type: Boolean,
        default:false      
    },
    comments:[commentSchema]
}, {
    timestamps: true
});
. . .
Now open dishRouter.js and update its code as follows:
const express = require('express');
const bodyParser = require('body-parser');
const mongoose = require('mongoose');
const Dishes = require('../models/dishes');
const dishRouter = express.Router();
dishRouter.use(bodyParser.json());
dishRouter.route('/')
.get((req,res,next) => {
    Dishes.find({})
    .then((dishes) => {
        res.statusCode = 200;
        res.setHeader('Content-Type', 'application/json');
        res.json(dishes);
    }, (err) => next(err))
    .catch((err) => next(err));
})
.post((req, res, next) => {
    Dishes.create(req.body)
    .then((dish) => {
        console.log('Dish Created ', dish);
        res.statusCode = 200;
        res.setHeader('Content-Type', 'application/json');
        res.json(dish);
    }, (err) => next(err))
    .catch((err) => next(err));
})
.put((req, res, next) => {
    res.statusCode = 403;
    res.end('PUT operation not supported on /dishes');
})
.delete((req, res, next) => {
    Dishes.remove({})
    .then((resp) => {
        res.statusCode = 200;
        res.setHeader('Content-Type', 'application/json');
        res.json(resp);
    }, (err) => next(err))
    .catch((err) => next(err));    
});
dishRouter.route('/:dishId')
.get((req,res,next) => {
    Dishes.findById(req.params.dishId)
    .then((dish) => {
        res.statusCode = 200;
        res.setHeader('Content-Type', 'application/json');
        res.json(dish);
    }, (err) => next(err))
    .catch((err) => next(err));
})
.post((req, res, next) => {
    res.statusCode = 403;
    res.end('POST operation not supported on /dishes/'+ req.params.dishId);
})
.put((req, res, next) => {
    Dishes.findByIdAndUpdate(req.params.dishId, {
        $set: req.body
    }, { new: true })
    .then((dish) => {
        res.statusCode = 200;
        res.setHeader('Content-Type', 'application/json');
        res.json(dish);
    }, (err) => next(err))
    .catch((err) => next(err));
})
.delete((req, res, next) => {
    Dishes.findByIdAndRemove(req.params.dishId)
    .then((resp) => {
        res.statusCode = 200;
        res.setHeader('Content-Type', 'application/json');
        res.json(resp);
    }, (err) => next(err))
    .catch((err) => next(err));
});
module.exports = dishRouter;
Save the changes and start the server. Make sure your MongoDB server is up and running.
You can now fire up postman and then perform several operations on the REST API. You can use the data for all the dishes provided in the db.json file given above in the Exercise Resources to test your server
Conclusions
In this exercise you developed a full-fledged REST API server with Express, Mongo and Mongoose.

Objectives and Outcomes
In this exercise, you will continue the integration of the REST API server based on the Express framework that you implemented earlier, together with the Mongoose schema and models to create a full-fledged REST API server. At the end of this exercise, you will be able to:
Add support for accessing and updating comments within the dishes.
Exercise Resources
db.json
Handling Comments
Add the following code to dishRouter.js to handle comments:
. . .
dishRouter.route('/:dishId/comments')
.get((req,res,next) => {
    Dishes.findById(req.params.dishId)
    .then((dish) => {
        if (dish != null) {
            res.statusCode = 200;
            res.setHeader('Content-Type', 'application/json');
            res.json(dish.comments);
        }
        else {
            err = new Error('Dish ' + req.params.dishId + ' not found');
            err.status = 404;
            return next(err);
        }
    }, (err) => next(err))
    .catch((err) => next(err));
})
.post((req, res, next) => {
    Dishes.findById(req.params.dishId)
    .then((dish) => {
        if (dish != null) {
            dish.comments.push(req.body);
            dish.save()
            .then((dish) => {
                res.statusCode = 200;
                res.setHeader('Content-Type', 'application/json');
                res.json(dish);                
            }, (err) => next(err));
        }
        else {
            err = new Error('Dish ' + req.params.dishId + ' not found');
            err.status = 404;
            return next(err);
        }
    }, (err) => next(err))
    .catch((err) => next(err));
})
.put((req, res, next) => {
    res.statusCode = 403;
    res.end('PUT operation not supported on /dishes/'
        + req.params.dishId + '/comments');
})
.delete((req, res, next) => {
    Dishes.findById(req.params.dishId)
    .then((dish) => {
        if (dish != null) {
            for (var i = (dish.comments.length -1); i >= 0; i--) {
                dish.comments.id(dish.comments[i]._id).remove();
            }
            dish.save()
            .then((dish) => {
                res.statusCode = 200;
                res.setHeader('Content-Type', 'application/json');
                res.json(dish);                
            }, (err) => next(err));
        }
        else {
            err = new Error('Dish ' + req.params.dishId + ' not found');
            err.status = 404;
            return next(err);
        }
    }, (err) => next(err))
    .catch((err) => next(err));    
});
dishRouter.route('/:dishId/comments/:commentId')
.get((req,res,next) => {
    Dishes.findById(req.params.dishId)
    .then((dish) => {
        if (dish != null && dish.comments.id(req.params.commentId) != null) {
            res.statusCode = 200;
            res.setHeader('Content-Type', 'application/json');
            res.json(dish.comments.id(req.params.commentId));
        }
        else if (dish == null) {
            err = new Error('Dish ' + req.params.dishId + ' not found');
            err.status = 404;
            return next(err);
        }
        else {
            err = new Error('Comment ' + req.params.commentId + ' not found');
            err.status = 404;
            return next(err);            
        }
    }, (err) => next(err))
    .catch((err) => next(err));
})
.post((req, res, next) => {
    res.statusCode = 403;
    res.end('POST operation not supported on /dishes/'+ req.params.dishId
        + '/comments/' + req.params.commentId);
})
.put((req, res, next) => {
    Dishes.findById(req.params.dishId)
    .then((dish) => {
        if (dish != null && dish.comments.id(req.params.commentId) != null) {
            if (req.body.rating) {
                dish.comments.id(req.params.commentId).rating = req.body.rating;
            }
            if (req.body.comment) {
                dish.comments.id(req.params.commentId).comment = req.body.comment;                
            }
            dish.save()
            .then((dish) => {
                res.statusCode = 200;
                res.setHeader('Content-Type', 'application/json');
                res.json(dish);                
            }, (err) => next(err));
        }
        else if (dish == null) {
            err = new Error('Dish ' + req.params.dishId + ' not found');
            err.status = 404;
            return next(err);
        }
        else {
            err = new Error('Comment ' + req.params.commentId + ' not found');
            err.status = 404;
            return next(err);            
        }
    }, (err) => next(err))
    .catch((err) => next(err));
})
.delete((req, res, next) => {
    Dishes.findById(req.params.dishId)
    .then((dish) => {
        if (dish != null && dish.comments.id(req.params.commentId) != null) {
            dish.comments.id(req.params.commentId).remove();
            dish.save()
            .then((dish) => {
                res.statusCode = 200;
                res.setHeader('Content-Type', 'application/json');
                res.json(dish);                
            }, (err) => next(err));
        }
        else if (dish == null) {
            err = new Error('Dish ' + req.params.dishId + ' not found');
            err.status = 404;
            return next(err);
        }
        else {
            err = new Error('Comment ' + req.params.commentId + ' not found');
            err.status = 404;
            return next(err);            
        }
    }, (err) => next(err))
    .catch((err) => next(err));
});
. . .
Save the changes and start the server. Make sure your MongoDB server is up and running.
You can now fire up postman and then perform several operations on the REST API. You can use the data for all the dishes provided in the db.json file given above in the Exercise Resources to test your server
Conclusions
In this exercise you continued to develop the full-fledged REST API server with Express, Mongo and Mongoose.

Task 1: Promotions
• Implement the Schema and Model for Promotions in promotions.js in the models folder
{
"name": "Weekend Grand Buffet",
"image": "images/buffet.png",
"label": "New",
"price": "19.99",
"description": "Featuring . . ."
}
• Update promoRouter.js to interact with the MongoDB:
– http://localhost:3000/promotions
– http://localhost:3000/promotions/:promoId
Task 2: Leaders
• Implement the Schema and Model for Leaders in leaders.js in the models folder
{
"name": "Peter Pan",
"image": "images/alberto.png",
"designation": "Chief Epicurious Officer",
"abbr": "CEO",
"description": "Our CEO, Peter, . . ."
}
• Update leaderRouter.js to interact with the MongoDB:
– http://localhost:3000/leaders
– http://localhost:3000/leaders/:leaderId


Express-Node.js-MongoDB
Basic Authentication
HTTP Basic Access Authentication
How we can authenticate users and then decide what kind of a user this client is? A very basic mechanism that will enable us to authenticate users is basic authentication in HTTP
Method for HTTP user agent to provide username and password with a request
Server can challenge a client to authenticate itself. 
Client needs to send the username and a password in response
If a client sends a request to server, and this client request does not include the authorization information, then the server will asking for the client to submit this information. The server challenges the client by including a header into the reply message coming in, the header with the type as www-authenticate. And then the second part where it specifies the type is where it'll specify what kind of authentication the client needs to submit. And also notice that the reply message will contain a 401 error code which is unauthorized, which stands for unauthorized. So when the reply comes back from the server side, then the client in response to this reply coming in. The client will have to send the request including a specific header field in the request message of the type authorization. And this authorization header field will contain some information in there. For a basic authentication, this information would be in the form of, as the first word here will be "basic", then followed by a space, and followed by a Base64 encoded string. This Base64 encoded string encodes the username and password in a particular format, and that includes that in the header.
So when the client sends this request then the server will extract the information from this authorization header in the request header and use this information in order to verify whether this is and authorized client request or not.
FA Knowledge Base > Course #5 - Server-side Development with NodeJS, Express and MongoDB > image2018-6-18 12:59:0.png
Authorization Header
The Authorization header is constructed as follows:
Username and password are combined into a string "username:password"
The resulting string literal is then encoded using Base64
The authorization method and a space, i.e."Basic" is then put before the encoded string

Authorization: Basic QWxhZGRpbjpvcGVulHNlc2FtZQ==
Express and Authentication
Express applications themselves are organized in a set of middleware. And the way the Express application works is that the middleware are applied to the request and the response message in the order in which it is declared in Express application (app.js file for example).
FA Knowledge Base > Course #5 - Server-side Development with NodeJS, Express and MongoDB > image2018-6-18 17:50:24.png
Objectives and Outcomes
In this exercise you will use basic authentication approach to authenticate users. At the end of this exercise, you will be able to:
Set up an Express server to handle basic authentication
Use the basic access authentication approach to do basic authentication.
Setting up Basic Authentication
You will continue with the Express REST API server that you have been working on in the previous module in the conFusionServer folder.
Open the app.js file and update its contents as follows:
. . .
function auth (req, res, next) {
  console.log(req.headers);
  var authHeader = req.headers.authorization;
  if (!authHeader) {
      var err = new Error('You are not authenticated!');
      res.setHeader('WWW-Authenticate', 'Basic');
      err.status = 401;
      next(err);
      return;
  }
  var auth = new Buffer(authHeader.split(' ')[1], 'base64').toString().split(':');
  var user = auth[0];
  var pass = auth[1];
  if (user == 'admin' && pass == 'password') {
      next(); // authorized
  } else {
      var err = new Error('You are not authenticated!');
      res.setHeader('WWW-Authenticate', 'Basic');      
      err.status = 401;
      next(err);
  }
}
app.use(auth);
. . .
Save the changes and start the server. Access the server from a browser by opening an incognito window and see the result.
Conclusions
In this exercise you learnt about performing basic authentication with username and password in a browser.

Cookies, Tea and err ... Express Sessions
In basic authentication the client will have to explicitly keep adding in the authorization field containing the user name and password for every request that the client sends to the server side. 
HTTP Cookies
Cookies are yet another mechanism that is provided that enables your server to be able to expect the client to store some information on the client side and include that information explicitly in each outgoing request. So instead of including your base-64 encoded username and password like we did in the basic authentication, using cookies, your server may set up an explicit piece of information on the client side which then will be included in each outgoing request from the client side.
Small piece of data sent from a web server and stored on the client side
Each subsequent request from the client side should include the cookie in the request header
FA Knowledge Base > Course #5 - Server-side Development with NodeJS, Express and MongoDB > image2018-6-20 12:26:29.png
Cookies are very useful for doing a lot of interesting things. And we can ensure that cookies can have sufficient integrity build into them so that they cannot be manipulated by anybody in between. How does this cookie setting inclusion in the outgoing request work?
When a client sends a request to the server side, if the client is authenticated on the server side, using basic authentication, then the server may in return/setup a cookie. Now to setup a cookie on the client's site, the server will include in the response message a header with the Set-Cookie header and the actual cookie in the header. Now when the client receives the response message from server containing the Set-Cookie header, it will setup the cookie on the client side. After that each subsequent request going from the client side will explicitly include a head field called as Cookie and actual header that contains as the value, the cookie information that has been sent by the server in the response message.Thereby when the server receives this request message it is enable to examine the cookie and surmise who this request is coming from.
This is where cookies prove very useful in being able to send authorization information: the first time you authenticate yourself, you send your username and password and the server sets up the cookie on your side. Subsequently, you only need to include the cookie in the outgoing request.
Cookies also can have expired date associated with them. Thereby, at that point the cookie will be deemed an expired and will no longer be valid.
Express and Cookies
Server can set a cookie as follows in any of the middleware: res.cookie(name, value, options)
Cookies are parsed in Express server using the cookie-parser middleware
var cookieParser = require('cookie-parser');
app.use(cookieParser());
Cookie-parser parses incoming cookies and attaches them to request 
req.cookies.name
Express and Signed Cookies
In order to protect the authenticity of the cookie, the cookies themselves can be signed by the server
Signed cookie: signed with a secret key on the server side 
Digital signature with key-hash message authentication code (verifiable)
Cookie parser supports signed cookies:
var cookieParser = require('cookie-parser');
app.use(cookieParser('secret key');
Parsed signed cookies made available as: 
req.signedCookies.name
Express Sessions
Cookies has limitations: they are a fixed size, so they cannot encode a lot of information about the client that the server can retrieve from the cookie. The cookie is used to just remind the server about which client is sending the request. Now if you want to have more elaborate mechanism to track information about a client, then on the server side you can setup what are called as sessions. 
Sessions is a generic mechanism that is available with any servers. The way it work is that the user session is set up on the server side. So this session itself is a combination of a cookie and a session ID, and the server-side tracks information associated with that session ID, or indexed by that session ID. so when a client sends a request over the server, from within the cookie the session ID is retrieved and that is used as an index into the server side.
Used to track user sessions
Combination of cookie with session id and server-side storage of information indexed by session id
Session information:
Stored by default in-memory (wiped out when server restarts)
Stored in permanent store on server side
Distributed session stone if using multiple replicated servers
express-session Middleware
var session = require('express-session');
var FileStore = require('session-file-store')(session);
 
app.use(session({
	name:'session-id',
	secret:'12345-67890-09876-54321',
	saveUninitialized: false,
	resave: false,
	store: new FileStore()
}));
Express session information available as: 
req.session
Express Session
Different properties of the sessions options object:
cookie: Options object for the session ID cookie. The default value is {path:'/', httpOnly:true, secure: false, maxAge: null)
genId: Function to generate the session ID. Default is use uuid
name: The name of the session ID cookie to set in the response (and read from in the request)
proxy: Trust the reverse proxy when setting secure cookies
resave: if true forces a session to be saved back to store even if it was not modified in the request
rolling: forces a cookie to be set on every request
saveUninitialized: if true it forces a newly created session without any modifications to be saved to the session store
secret: it is a required option and is used for signing the session ID cookie
store: session store instance. Default is to use memory store
unset: controls the handling of session object in the store after it is unset. Either delete or keep the session object. Default is to keep the session object
Objectives and Outcomes
In this exercise you will examine the use of cookies for authentication. The server will send a signed cookie to the client upon successful authentication, and expects the client to include the cookie with every subsequent request. At the end of this exercise, you will be able to:
Set up your Express application to send signed cookies.
Set up your Express application to parse the cookies in the header of the incoming request messages
Using cookie-parser
The cookie-parser Express middleware is already included in the Express REST API application. If you need to add Cookie parser middleware then you can install the NPM module as follows:
     npm install cookie-parser --save
Update app.js as follows:
. . .
app.use(cookieParser('12345-67890-09876-54321'));
function auth (req, res, next) {
  if (!req.signedCookies.user) {
    var authHeader = req.headers.authorization;
    if (!authHeader) {
        var err = new Error('You are not authenticated!');
        res.setHeader('WWW-Authenticate', 'Basic');              
        err.status = 401;
        next(err);
        return;
    }
    var auth = new Buffer(authHeader.split(' ')[1], 'base64').toString().split(':');
    var user = auth[0];
    var pass = auth[1];
    if (user == 'admin' && pass == 'password') {
        res.cookie('user','admin',{signed: true});
        next(); // authorized
    } else {
        var err = new Error('You are not authenticated!');
        res.setHeader('WWW-Authenticate', 'Basic');              
        err.status = 401;
        next(err);
    }
  }
  else {
      if (req.signedCookies.user === 'admin') {
          next();
      }
      else {
          var err = new Error('You are not authenticated!');
          err.status = 401;
          next(err);
      }
  }
}
. . .
Save the changes, run the server and test the behavior.
Conclusions
In this exercise you examined the use of cookies for tracking authenticated users so that subsequent access to the server can be enabled without need for authentication.

Objectives and Outcomes
In this exercise you will use Express sessions to track authenticated users so as to enable authenticated access to server resources. At the end of this exercise you will be able to:
Set up your Express server to use Express sessions to track authenticated users
Enable clients to access secure resources on the server after authentication.
Installing express-session
Still in the conFusionServer folder, install express-session and session-file-store Node modules as follows:
     npm install express-session session-file-store --save
Using express-session
Then, update app.js as follows to use Express session:
. . .
var session = require('express-session');
var FileStore = require('session-file-store')(session);
. . .
app.use(session({
  name: 'session-id',
  secret: '12345-67890-09876-54321',
  saveUninitialized: false,
  resave: false,
  store: new FileStore()
}));
function auth (req, res, next) {
    console.log(req.session);
    if (!req.session.user) {
        var authHeader = req.headers.authorization;
        if (!authHeader) {
            var err = new Error('You are not authenticated!');
            res.setHeader('WWW-Authenticate', 'Basic');                        
            err.status = 401;
            next(err);
            return;
        }
        var auth = new Buffer(authHeader.split(' ')[1], 'base64').toString().split(':');
        var user = auth[0];
        var pass = auth[1];
        if (user == 'admin' && pass == 'password') {
            req.session.user = 'admin';
            next(); // authorized
        } else {
            var err = new Error('You are not authenticated!');
            res.setHeader('WWW-Authenticate', 'Basic');
            err.status = 401;
            next(err);
        }
    }
    else {
        if (req.session.user === 'admin') {
            console.log('req.session: ',req.session);
            next();
        }
        else {
            var err = new Error('You are not authenticated!');
            err.status = 401;
            next(err);
        }
    }
}
. . .
Save the changes, run the server and examine the behavior.
Conclusions
In this exercise you set up the Express server to use express-session to track authenticated users to provide access to secure resources.

Objectives and Outcomes
In this exercise you will continue to use Express sessions to track authenticated users so as to enable authenticated access to server resources. At the end of this exercise you will be able to:
Set up a method for users to register.
Authenticate registered users to enable them to access secure resources.
Enable clients to access secure resources on the server after authentication.
User Model and User Authentication
Add a new Mongoose model for users in the file named user.js in the models folder, and add the following to it:
var mongoose = require('mongoose');
var Schema = mongoose.Schema;
var User = new Schema({
    username: {
        type: String,
        required: true,
        unique: true
    },
    password:  {
        type: String,
        required: true
    },
    admin:   {
        type: Boolean,
        default: false
    }
});
module.exports = mongoose.model('User', User);
Update users.js in the routes folder to support user registration, login and logout:
. . .
const bodyParser = require('body-parser');
var User = require('../models/user');
router.use(bodyParser.json());
. . .
router.post('/signup', (req, res, next) => {
  User.findOne({username: req.body.username})
  .then((user) => {
    if(user != null) {
      var err = new Error('User ' + req.body.username + ' already exists!');
      err.status = 403;
      next(err);
    }
    else {
      return User.create({
        username: req.body.username,
        password: req.body.password});
    }
  })
  .then((user) => {
    res.statusCode = 200;
    res.setHeader('Content-Type', 'application/json');
    res.json({status: 'Registration Successful!', user: user});
  }, (err) => next(err))
  .catch((err) => next(err));
});
router.post('/login', (req, res, next) => {
  if(!req.session.user) {
    var authHeader = req.headers.authorization;
    
    if (!authHeader) {
      var err = new Error('You are not authenticated!');
      res.setHeader('WWW-Authenticate', 'Basic');
      err.status = 401;
      return next(err);
    }
  
    var auth = new Buffer(authHeader.split(' ')[1], 'base64').toString().split(':');
    var username = auth[0];
    var password = auth[1];
  
    User.findOne({username: username})
    .then((user) => {
      if (user === null) {
        var err = new Error('User ' + username + ' does not exist!');
        err.status = 403;
        return next(err);
      }
      else if (user.password !== password) {
        var err = new Error('Your password is incorrect!');
        err.status = 403;
        return next(err);
      }
      else if (user.username === username && user.password === password) {
        req.session.user = 'authenticated';
        res.statusCode = 200;
        res.setHeader('Content-Type', 'text/plain');
        res.end('You are authenticated!')
      }
    })
    .catch((err) => next(err));
  }
  else {
    res.statusCode = 200;
    res.setHeader('Content-Type', 'text/plain');
    res.end('You are already authenticated!');
  }
})
router.get('/logout', (req, res) => {
  if (req.session) {
    req.session.destroy();
    res.clearCookie('session-id');
    res.redirect('/');
  }
  else {
    var err = new Error('You are not logged in!');
    err.status = 403;
    next(err);
  }
});
. . .
Next, update app.js as follows to use the user authentication support:
. . .

app.use('/', index);
app.use('/users', users);
function auth (req, res, next) {
    console.log(req.session);
  if(!req.session.user) {
      var err = new Error('You are not authenticated!');
      err.status = 403;
      return next(err);
  }
  else {
    if (req.session.user === 'authenticated') {
      next();
    }
    else {
      var err = new Error('You are not authenticated!');
      err.status = 403;
      return next(err);
    }
  }
}
. . .
Save the changes and test the server.
Conclusions
In this exercise you built the support for user registration and authentication.

User Authentication with Passport
Passport
Authentication middleware for Node.js
Modular, flexible
Supports various strategies for authentication
Local strategy
OpenID
Oauth (Facebook, Twitter, G+ etc.) single sign-on
Supports sessions (optional)
Installing
npm install passport --save
Passport Example
app.post('/login', passport.authenticate('local'), (req, res) => {
	// If this function gets called, authentication was successful,
	// 'req.user' contains the authenticated user.
	res.reditect('/users/' + req.user.username);
});
Passport-Local
Passport strategy for authenticating a user with a username and password
Installing:
npm install passport-local --save
Passport-Local Usage
passport.use(new LocalStrategy(function(username, password, done) {
	User.findOne({username: username}, function (err, user) {
		if (err) {return done(err);}
		if (user) {return done(null, false);}
		if (!user.verifyPassword(password)) {return done(null, false);}
		return done(null, user);
	}
}));
Passport-Local-Mongoose
Mongoose plugin to simplify building username and password login
Installing:
npm install passport-local-mongoose --save
Makes available Mongoose schema support for managing users
Adds Username, hash and salt field to store the username, the hashed password and the salt value
Additional methods to the User schema to support passport local authentication
Passport-Local-Mongoose Example
var mongoose = require('mongoose');
Schema = mongose.Schema;
passportLocalMongoose = require('passport-local-mongoose');
 
var User = new Schema({});
User.plugin(passportLocalMongoose);
module.exports = mongoose.model('User', User);
Passport/Passport-Local Configuration
// requires the model with Passport-Local mongoose plugged in 
var user = require('./models/user');
 
// user static authenticate method of model in LocalStrategy
passport.use(new LocalStrategy(User.authenticate()));
 
// use static serialize and deserialize of model for passport session support
passport.serializeUser(User.serializeUser());
passport.deserializeUser(User.deserializeUser());

Objectives and Outcomes
In this exercise, you will explore user authentication with JSON web tokens and the Passport module. You will be able to control access to some routes within your REST server. At the end of this exercise, you will be able to:
Use JSON web tokens for token-based user authentication
Use Passport module together with passport-local and passport-local-mongoose for setting up local authentication within your server.
Installing passport-jwt and jsonwebtoken Node Modules
You will continue working with the Express REST API Server in the conFusionServer folder. You will modify this project to set up user authentication support using tokens and Passport.
Install the passport-jwt and the jsonwebtoken modules as follows:
     npm install passport-jwt jsonwebtoken --save
Updating the App to use JSON Web Tokens
Create a new file named config.js and add the following code to it:
module.exports = {
    'secretKey': '12345-67890-09876-54321',
    'mongoUrl' : 'mongodb://localhost:27017/conFusion'
}
Supporting JSON Web Tokens and Verification
Update authenticate.js as follows:
. . .
var JwtStrategy = require('passport-jwt').Strategy;
var ExtractJwt = require('passport-jwt').ExtractJwt;
var jwt = require('jsonwebtoken'); // used to create, sign, and verify tokens
var config = require('./config.js');
. . .

exports.getToken = function(user) {
    return jwt.sign(user, config.secretKey,
        {expiresIn: 3600});
};
var opts = {};
opts.jwtFromRequest = ExtractJwt.fromAuthHeaderAsBearerToken();
opts.secretOrKey = config.secretKey;
exports.jwtPassport = passport.use(new JwtStrategy(opts,
    (jwt_payload, done) => {
        console.log("JWT payload: ", jwt_payload);
        User.findOne({_id: jwt_payload._id}, (err, user) => {
            if (err) {
                return done(err, false);
            }
            else if (user) {
                return done(null, user);
            }
            else {
                return done(null, false);
            }
        });
    }));
exports.verifyUser = passport.authenticate('jwt', {session: false});
Open users.js file in the routes folder and update the code as follows:
. . .
var authenticate = require('../authenticate');
. . .
router.post('/login', passport.authenticate('local'), (req, res) => {
  var token = authenticate.getToken({_id: req.user._id});
  res.statusCode = 200;
  res.setHeader('Content-Type', 'application/json');
  res.json({success: true, token: token, status: 'You are successfully logged in!'});
});
. . .
Update app.js to remove the auth function and the app.use(auth), and update as follows:
. . .
var config = require('./config');

. . .
const url = config.mongoUrl;
. . .
Controlling Routes with Authentication
Open dishRouter.js and updated the code for the '/' route as follows:
. . .
var authenticate = require('../authenticate');
. . .

dishRouter.route('/')

.post(authenticate.verifyUser, (req, res, next) => {
   . . .
})
.put(authenticate.verifyUser, (req, res, next) => {
   . . .
})
.delete(authenticate.verifyUser, (req, res, next) => {
   . . .
});

dishRouter.route('/:dishId')

.post(authenticate.verifyUser, (req, res, next) => {
   . . .
})
.put(authenticate.verifyUser, (req, res, next) => {
   . . .
})
.delete(authenticate.verifyUser, (req, res, next) => {
   . . .
});

dishRouter.route('/:dishId/comments')

.post(authenticate.verifyUser, (req, res, next) => {
   . . .
})
.put(authenticate.verifyUser, (req, res, next) => {
   . . .
})
.delete(authenticate.verifyUser, (req, res, next) => {
   . . .
});

dishRouter.route('/:dishId/comments/:commentId')

.post(authenticate.verifyUser, (req, res, next) => {
   . . .
})
.put(authenticate.verifyUser, (req, res, next) => {
   . . .
})
.delete(authenticate.verifyUser, (req, res, next) => {
   . . .
});

. . .
Do similar updates to promoRouter.js and leaderRouter.js.
Save the changes and test the server by sending various requests.
Conclusions
In this exercise you used token-based verification together with the Passport module to verify the authenticity of users and control access to routes in a REST API server.

Mongoose Population
MongoDB and Relations
NoSQL databases like MongoDB normally do not explicitly support relations like the SQL databases
All documents are normally expected to be self-contained
However, you can store references to other documents within a document by using ObjectIds
Monsoose does not have joins (joins, the way we talk about joins in the SQL world)
Referencing Documents Example
Consider the dishes documents that used in the exercise:
Comments are posted by users
We already have a user document containing user's information
Referencing the user document within the comment sub-document using ObjectId
Modified Comment Schema
var commentSchema = new Schema({
	rating: {type: Number, min: 1, max: 5, required: true},
	comment: {type: String, required: true},
	author: {
		type: mongoose.Schema.Types.ObjectId,
		ref: 'User'
	}
});
Mongoose Population
Population is the process of automatically replacing specified paths within a document with documents from another collection
This is where the cross-reference with ObjectIds help
Dishes
    .find({})
    .populate('comments.author')
    .then((err, dish) {
	    ....
});

Objectives and Outcomes
In this exercise you will learn about how you can reference one document from another in MongoDB. In addition you will use Mongoose population to populate information in a document from a referenced document. At the end of this exercise, you will be able to:
Use Mongoose population to cross-reference users within a comment
Populate the comments with the users’ information upon querying
Using Mongoose Population
Open user.js and update the code for the schema as follows:
. . .
var User = new Schema({
    firstname: {
      type: String,
        default: ''
    },
    lastname: {
      type: String,
        default: ''
    },
    admin:   {
        type: Boolean,
        default: false
    }
});
. . .
Open dishes.js and update the comment schema as follows:
. . .
var commentSchema = new Schema({
    rating:  {
        type: Number,
        min: 1,
        max: 5,
        required: true
    },
    comment:  {
        type: String,
        required: true
    },
    author: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'User'
    }
}, {
    timestamps: true
});
. . .
Open dishRouter.js and update the routers and the methods as shown below:
. . .
dishRouter.route('/')
.get((req,res,next) => {
    Dishes.find({})
    .populate('comments.author')
    .then((dishes) => {
        res.statusCode = 200;
        res.setHeader('Content-Type', 'application/json');
        res.json(dishes);
    }, (err) => next(err))
    .catch((err) => next(err));
})
. . .
dishRouter.route('/:dishId')
.get((req,res,next) => {
    Dishes.findById(req.params.dishId)
    .populate('comments.author')
    .then((dish) => {
        res.statusCode = 200;
        res.setHeader('Content-Type', 'application/json');
        res.json(dish);
    }, (err) => next(err))
    .catch((err) => next(err));
})
. . .
dishRouter.route('/:dishId/comments')
.get((req,res,next) => {
    Dishes.findById(req.params.dishId)
    .populate('comments.author')
    .then((dish) => {
        if (dish != null) {
            res.statusCode = 200;
            res.setHeader('Content-Type', 'application/json');
            res.json(dish.comments);
        }
        else {
            err = new Error('Dish ' + req.params.dishId + ' not found');
            err.status = 404;
            return next(err);
        }
    }, (err) => next(err))
    .catch((err) => next(err));
})
.post(authenticate.verifyUser, (req, res, next) => {
    Dishes.findById(req.params.dishId)
    .then((dish) => {
        if (dish != null) {
            req.body.author = req.user._id;
            dish.comments.push(req.body);
            dish.save()
            .then((dish) => {
                res.statusCode = 200;
                res.setHeader('Content-Type', 'application/json');
                res.json(dish);                
            }, (err) => next(err));
        }
        else {
            err = new Error('Dish ' + req.params.dishId + ' not found');
            err.status = 404;
            return next(err);
        }
    }, (err) => next(err))
    .catch((err) => next(err));
})
. . .
dishRouter.route('/:dishId/comments/:commentId')
.get((req,res,next) => {
    Dishes.findById(req.params.dishId)
    .populate('comments.author')    
    .then((dish) => {
        if (dish != null && dish.comments.id(req.params.commentId) != null) {
            res.statusCode = 200;
            res.setHeader('Content-Type', 'application/json');
            res.json(dish.comments.id(req.params.commentId));
        }
        else if (dish == null) {
            err = new Error('Dish ' + req.params.dishId + ' not found');
            err.status = 404;
            return next(err);
        }
        else {
            err = new Error('Comment ' + req.params.commentId + ' not found');
            err.status = 404;
            return next(err);            
        }
    }, (err) => next(err))
    .catch((err) => next(err));
})

. . .
Open users.js and update the register function as follows:
. . .
router.post('/signup', (req, res, next) => {
  User.register(new User({username: req.body.username}), 
    req.body.password, (err, user) => {
    if(err) {
      res.statusCode = 500;
      res.setHeader('Content-Type', 'application/json');
      res.json({err: err});
    }
    else {
      if (req.body.firstname)
        user.firstname = req.body.firstname;
      if (req.body.lastname)
        user.lastname = req.body.lastname;
      user.save((err, user) => {
        if (err) {
          res.statusCode = 500;
          res.setHeader('Content-Type', 'application/json');
          res.json({err: err});
          return ;
        }
        passport.authenticate('local')(req, res, () => {
          res.statusCode = 200;
          res.setHeader('Content-Type', 'application/json');
          res.json({success: true, status: 'Registration Successful!'});
        });
      });
    }
  });
});
. . .
Save all the changes and start the server and test.
If you happen to have a registered user in your MongoDB, then use the Mongo REPL to delete the user.
Conclusions
In this exercise you learnt about cross-referencing Mongo documents using the ObjectId. In addition you learnt about using Mongoose population support for populating documents.

HTTPS and Secure Communication
Upload Files
Cross - Origin Resource Sharing
OAuth and User Authentication
Backend as a Service (BaaS)