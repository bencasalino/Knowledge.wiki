# Express

Resources: 

http://expressjs.com/en/starter/hello-world.html 

http://expressjs.com/en/starter/installing.html 

https://scotch.io/tutorials/how-to-deploy-a-node-js-app-to-heroku 

> **Back-end**  - server, github repo , heroku

> **Front-end**  - client , github repo , firebase



# Middleware
# Body-parser
# Nodemon
# CORS

[Best CORS Article](https://www.codecademy.com/articles/what-is-cors)

> Resources on servers (like web pages) often make requests to load resources on other servers. CORS gives access to each side to communicate and send resources. 

> When you use a web browser, you are likely attempting to access a distinct website (hosted on a server). Websites often request these hosted resources from different locations (servers) on the Internet. Security policies on servers mitigate the risks associated with requesting assets hosted on different server and an example of a security policy: __same-origin__

> The same-origin policy is very restrictive. Under this policy, a document (i.e., like a web page) hosted on server A can only interact with other documents that are also on server A. In short, the same-origin policy enforces that documents that interact with each other have the __same origin__ . 

Example: 

If you used a web browser to navigate from URL1 to 

> http://www.example.com/hello-world.html

 ...you would be allowed to do so because the protocol (HTTP), host (example.com), and port (80) of each URL match one another. (Port 80 is the default port.) The same-origin policy requires that all parts of the origin match.

> https://www.en.example.com/hello.html

Navigating to the above URL from URL1, however, would not be allowed because of the different protocol (HTTPS) and host (en.example.com).

As you can see, not having a security policy can be risky, but a security policy like same-origin is a bit too restrictive. Thankfully, there are security policies that strike a mix of both, like cross-origin, which has evolved into the __cross-origin resource sharing standard__, often abbreviated as **CORS**.

A request for a resource (like an image or a font) outside of the origin is known as a cross-origin request. CORS (cross-origin resource sharing) manages cross-origin requests. AKA Same Origin Policy. 

## CORS with Node 


Implementing the request headers to set up CORS correctly depends on the language and framework of the backend.
For example, if you are using Node, you can use setHeader(), as shown below:

> response.setHeader('Content-Type', 'text/html');

## CORS with Express (via middleware) 

> $ npm install cors

```
var express = require('express');
var cors = require('cors');
var app = express();

app.use(cors());

app.get('/hello/:id', function (req, res, next) {
  res.json({msg: 'Hello world, we are CORS-enabled!'});
});

app.listen(80, function () {
  console.log('CORS-enabled web server is listening on port 80');
});
```
