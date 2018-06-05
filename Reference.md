
App, Application
> An application is a program that runs on a computer that is built to do specific tasks to the benefit of the user.

Web Application
>  A web application is the same as a regular application, but runs on a server instead. The advantage of this is that your application is now accessible to anyone with a web browser, without them having to download it on their computer.

Frontend, Client-side
> The user interface or client side of an application is what the user interacts with, which is also referred to as “frontend” as it has a lot to do with the appearance, experience, and interface of the application.

Backend, Server-side
> The server side of an application is where all the business logic and authentication logic happens. “Server-side” is also called the “backend” of the app so there’s not necessarily any interface here to interact with.
Stack: These are our language, tools, utilities, frameworks, networks and services used to run an app.

Full-stack
>  A full-stack developer is a developer who can program both an application’s frontend and its backend. This is a reasonably complicated skill to master as frontend programming is very different from backend programming and each requires a unique way of thinking.



CDN 
> content delivery network


Headless browsers 
> Are a web browser without a graphical user interface that can be controlled from a command line interface programmatically for the purpose of web page automation (e.g., functional testing, scraping, unit testing, etc.). Think of headless browsers as a browser that you can run from the command line that can retrieve and traverse web pages.

Single Page Application(SPA)
> For a given piece of content, sending only data is faster than sending entire HTML pages. The client can swap in content instantly without having to ever refresh the browser window (thus the term “Single Page App”). 

> Cons: The initial load takes longer since the “data to HTML” codebase can grow quite large. You now need a place to store and manage the data on the client too, in case you want to cache it or inspect it. More is happening on the client side and can increase the complexity. 

Design Patterns
> Patterns are formalized best practices that the programmer can use to solve common problems when designing an application or system. It is a description or template for how to solve a problem that can be used in many different situations. Not a finished design that can be transformed directly into source or machine code. 

> Example: Accumulator Pattern: define the variable, iterate over the array, return the variable. 

RegEx 
> define 

[Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions) 

# Bits/Binary

Bits
>  are any kind of two-valued things, usually described as zeros and ones. Inside the computer, they take forms such as a high or low electrical charge, a strong or weak signal, or a shiny or dull spot on the surface of a CD. Any piece of discrete information can be reduced to a sequence of zeros and ones and thus represented in bits.

> For example, we can express the number 13 in bits. It works the same way as a decimal number, but instead of 10 different digits, you have only 2, and the weight of each increases by a factor of 2 from right to left. Here are the bits that make up the number 13, with the weights of the digits shown below them:

```
   0   0   0   0   1   1   0   1 ← number trying to get (13) 
 128  64  32  16   8   4   2   1 ← binary digits 
```
> (Similarly, given 64 binary digits, you can represent 264 different numbers, which is about 18 quintillion (an 18 with 18 zeros after it). That’s a lot.)

> So that’s the binary number 00001101. Its non-zero digits stand for 8, 4, and 1, and add up to 13.
> For non-whole numbers js can store up to 15 zeros for decimals. 


# HTTP/Routing

HTTP
> Hypertext Transfer Protocol: HTTP is the underlying protocol used by the World Wide Web and this protocol defines how messages are formatted and transmitted, and what actions Web servers and browsers should take in response to various commands. 

> For example, when you enter a URL in your browser, this actually sends an HTTP command to the Web server directing it to fetch and transmit the requested Web page. The other main standard that controls how the World Wide Web works is HTML, which covers how Web pages are formatted and displayed.

HTTPS 
>  Hypertext Transfer Protocol (Secure):  The 'S' stands for 'Secure'. It means all communications between your browser and the website are encrypted.


SSL and TLS
> Are two popular protocols used on top of HTTP to make HTTP into HTTPS, and therefore a secure protocol for transferring data.
 

Mutable/immutable and Temporal Dead Zone
> define


API 
> API’s are sets of functions and procedures that allow the creation of applications. An API enables access to the features or data of an operating system, application, or another service.

AJAX 
> With AJAX, web applications can send and retrieve data from a server asynchronously (in the background) without interfering with the display and behavior of the existing page.

JSON
> JSON is an open-standard file format that uses human-readable text to transmit data objects consisting of key–value pairs and array data types.

YAML, yml
> YAML is a human-readable data serialization language. It is commonly used for configuration files but could be used in many applications where data is being stored or transmitted. It is also a superset of JSON since YAML 1.2. YAML targets many of the same communications applications as XML but has a minimal syntax

XML 
> XML (Extensible Markup Language) is a meta markup language that is now widely used. In computing, Extensible Markup Language (XML) is a markup language that defines a set of rules for encoding documents in a format that is both human-readable and machine-readable. 

XHTML 
> define


ENV
>  An environment variable is a dynamically named value that can affect the way running processes will behave on a computer. This is used for, e.g., storing secret access keys and passwords.

Node Modules (node_modules)
> This is a folder in most modern web applications where various mini-frameworks and utility tools are located.

Package.json 
> This is a file in the root directory of most modern web applications. It details the dependencies used in the applications and the steps to start run it.

CI/CD (continuous integration/development) 
> This refers to the combined practices of continuous integration (merging every developer on the team’s copy of the application into a main project at least once per day) and continuous delivery (the practice of working in very small increments that you can continuously release, instead of one big release every few months).

Functional Programming
> A programming paradigm (the style of building programs) that treats the processing of data as absolute and avoids changing both state and mutable data. This is becoming very trendy at the moment.

Static or Dynamic Typing:
>  This refers to declaring variables with a type (ie. string, boolean, etc) before running the code or allowing it be changed during execution.

Markup and Markdown
> Markup is a generic term for describing languages that describe the format of a document, whereas Markdown is one of these specific languages.

Cross-platform
> These are applications and programs that can run on different operating systems (MacOS, Windows, Linux) without having to write platform-specific code.

Native vs. PWA vs. Hybrid: 
> These are different types of smartphone applications. A native application is written specifically for one platform, most commonly Java for Android and Swift for iOS respectively. Progressive Web Apps (PWAs) are a very new method to create smartphone apps where a web application runs on a smartphone without any installation required. Lastly, hybrid applications are applications which are written for the web but then passes through a program that uses that code and outputs native code (e.g., Cordova).


## Languages 

PHP / Laravel / Wordpress / Drupal 
> PHP the Hypertext Preprocessor is a server-side scripting language that often gets paired with JavaScript instead of Node.js. PHP is still in extensive use today for its ease of use, availability, and compatibility (it still powers the majority of servers). PHP has grown to the point of being used now as a general-purpose programming language on the web instead of just a scripting language. It’s still receiving frequent updates and has a variety of tutorials for anyone willing to get started with it. PHP has also seen tremendous leaps recently with the official release of PHP version 7, adding significant improvements such as an updated engine, twice the speed, better error handling, and more.

Ruby / Rails / Gem
> Ruby is a dynamic, object-oriented general-purpose programming language, the first official programming language in this list. Ruby is a well-liked and popular choice for programming languages for its wide variety of uses and stable releases. On the web, Ruby has been popular since the advent of Ruby on Rails which we will get into in our frameworks section.

Python / Framework-Django 
> Python is an interpreted, general-purpose programming language. Just like Ruby, Python is famous for its variety of use cases and simple programming typing style. Python is also used a lot in University classes of Computer Science making the language very well known throughout the community as students enter the work field. Python also has a popular web framework (Django) which we will get into, but it’s important to know that if you’re interested in going into any of the fields of Artificial Intelligence, Machine Learning or Big Data that you will need this. Python is irreplaceable due to its frequent use in tutorials and examples, mainly if you will be processing vast amounts of data.

Golang / Go 
> Golang (or Go) is one of the newer languages in web development but it has exploded in popularity. It is a typed and compiled language known for its minimalistic approach and focus on developer experience. The language was created by Google and has quickly grown in popularity with top tech companies as their favorite language to build micro-services.


ASP.NET / Sitecore
> ASP.NET is a server-side programming language designed by Microsoft in order to create dynamic pages back in 2002. .NET has evolved since then and is still used, e.g., Sitecore.

C#
> C# (pronounced C-sharp) is a C-language derivative general purpose programming language designed by Microsoft that takes the object-oriented nature of C++ further. This language can be used online for the server-side but gets commonly used for Windows-based programming, especially for games. One of the best-known uses of C# is in the game engine Unity 3D.

C++ 
> define 

Rust 
> define 

Swift 
> define 

Java
> Java is a popular object-oriented general purpose programming language that is relatively infamous in the web development community. The reason for this is twofold: primarily Java is overkill for most web applications and the time required to implement a change takes a lot longer in comparison to a lot of the previously mentioned languages. Java is still definitely used in the web development community, one famous example being Twitter which was initially running Ruby on Rails, switched over to Java to meet their scaling demands.

# Data 

## Relational Databases 

SQL / mySQL 
> The most frequently used way to store data is through a SQL database, SQL stands for Structured Query Language, and in essence, that means your data gets stored in a structured manner but is still accessible in its raw form. SQL databases are notable for their relational structure with tables. Think of these tables as data “types” (consider Users and Purchases as two separate tables) and the relationship between them being how many Users purchased a certain item. Each row in this table is a single data point, also referred to as a “record,” and each column is a property of this data point.

MariaDB 
> MariaDB is a fork (alternate version) of MySQL with a focus to remain free to use. 

Postgres / PostgreSQL 
> define 

## Non relational Databases / NoSQL
> A bit newer to the scene, but rapidly gaining popularity are NoSQL databases. NoSQL databases appear very similar to JSON file structures: one big tree or list of data, without any real relationships between two data points or entities. These databases are super efficient and very fast. Take for example a request for User data, with a SQL database it will need to request and receive each relationship of the User entity before being able to respond with the data, whereas with a NoSQL database it can simply grab the data points in the list and respond with them. What NoSQL gains in speed, it makes the tradeoff in building data relationships.


MongoDB
> The most popular NoSQL database currently is MongoDB. MongoDB is noticeably faster than SQL databases they use flat JSON-like documents with schemas, instead of full-fledged tables. These allow the retrieval of data to be very efficient and keeps the data structure reasonably uncomplicated. MongoDB also gets paired up very often with Node-based environments. 

Redis 
> databases available for use. Redis is even more simplified than MongoDB databases as Redis only allow key-value pairs (an id name with its value). MongoDB is used primarily as a regular database to store user data, items storage, etc., whereas Redis excels in storing smaller values like sessions, chats, and transactions.

REST
> In the context of APIs, REST has been the most popular way for web APIs to communicate with one another. REST stands for Representational State Transfer and allows you to transfer and manipulate data over a protocol (e.g., HTTP(S) or (S)FTP) connection through an XMLHttpRequest, usually utilizing AJAX in your JavaScript code, or equivalent in your stack.

> Process... you make the data you would like to expose (share or made visible for the API) through a link on your server (e.g., /server/users). Then, when users point their AJAX request to that link and pass the proper parameters or credentials, they will be able to receive that data in their application. These steps are achieved by using four basic commands when using the HTTP(S) connection: to retrieve data (“GET” request), provide or create data (“POST” request), update or replace existing data (“PUT” request) and to delete data (“DELETE” command). These are usually abbreviated to CRUD which stands for Create, Read, Update and Delete.


# GraphQL

 GraphQL 
> is all about data communication. You have a client and a server and both of them need to talk with each other. The client needs to tell the server what data it needs, and the server needs to fulfill this client’s data requirement with actual data. GraphQL steps into the middle of this communication.

Falcor 
> Netflix's version of GraphQL 

> Both these languages solve the same problem of being able to fetch data programmatically. GraphQL is a bit more advanced than Falcor, but that also means it has a steeper learning curve. What these languages do is that instead of pinging multiple endpoints for various data points (consider /api/users/ and /api/products/ to fetch all the users and products in order to match which products a user has) these languages allow you to ping just one endpoint (e.g., /api/data/) and be able to tell it exactly what you want (this is called a query). Your query could be a simple request of providing you with a list of users, but even more complicated requests such as the top three users, with their ten most recent purchases and the top three friends they interact with the most. All of this is possible by merely asking that single endpoint what you need.

> There are many advantages, but the real benefit is that a frontend developer can change just about everything about the client side of the application, without needing a backend developer’s assistance. This feature alone provides greater autonomy for each developer and faster iterations over the product.

 
