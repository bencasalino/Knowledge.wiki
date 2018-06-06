# Debugging

Debugging Workflow and Questions to ask yourself.

> What did you expect your code to do? 
> What did your code do instead AND how do you know it’s doing this?
> Where do you believe the “bug” lives at the moment? 
> Clear any unrelated errors that could be conflicting?
Would it make more sense to run this code locally to speed up debugging time spent? 
Console log in multiple places. ← uses strings to label your logs!
Comments out code to isolate the problem or code that could be affecting the problem.  

Unexpected brackets are a red flag, syntax errors can throw the wrong number line be sure to inspect the error and lines associated. 
Check the docs for the language to see if they have specific error messages documented. 

Where to look for error messages: 
-Dev Tools → Console
-Server running locally ← terminal tab
-Server on Heroku → $ heroku logs --tail 
-Postman → Response headers tab in the upper right corner of the response box. 

HTTP Status Codes:
Browser →Dev Tools → Network 
https://developer.mozilla.org/en-US/docs/Web/HTTP/Status
100 - Informational 
200 - Success 
300 - Redirection
400 - Client Side 
500 - Server Side 

Information Responses: 
100 Continue → This interim response indicates that everything so far is OK and that the client should continue with the request or ignore it if it is already finished.

Successful Responses: 
200 OK→ The request has succeeded. The meaning of a success varies depending on the HTTP method:
GET: The resource has been fetched and is transmitted in the message body.
HEAD: The entity headers are in the message body.
PUT or POST: The resource describing the result of the action is transmitted in the message body.
TRACE: The message body contains the request message as received by the server
201 Created→ The request has succeeded and a new resource has been created as a result of it. This is typically the response sent after a POST request, or after some PUT requests.
202 Accepted → The request has been received but not yet acted upon.
204, 205, 206 →  No, Reset and Partial Content 

Redirection Responses: 
300 Multiple Choice, 302 Found, 307-308 Redirect 

Client Error Responses: 
```
400 Bad Request
401 Unauthorized 
403 Forbidden 
404 Not Found 
408 Request Timeout
```

Server Error Responses: 
```
500 Internal Server Error 
502 Bad Gateway
503 Service Unavailable
504 Gateway Timeout
511 Network Authentication Required 
```

Debugging Resources: 
[ Debug 1 ](http://blog.codeunion.io/2014/09/03/teaching-novices-how-to-debug-code/)
[ Debug 2 ](http://blog.codeunion.io/2014/09/03/teaching-novices-how-to-debug-code/ )
[ Debug 3 ] ( https://github.com/baker-marlena/wiki/wiki/Debugging )   

# Error Handling

Throw/Try/Catch Statement: 
throw Statement
> the throw statement throws (generates) an error. When an error occurs, JavaScript will normally stop, and generate an error message. The technical term for this is: JavaScript will throw an error or throw an exception. 

> The throw statement allows you to create a custom error.


try/catch/finally statements
>  handles some or all of the errors that may occur in a block of code, while still running code. Note: The catch and finally statements are both optional, but you need to use one of them (if not both) while using the try statement.

> try statement allows you to define a block of code to be tested for errors while it is being executed.

> catch statement allows you to define a block of code to be executed, if an error occurs in the try block.
finally statement lets you execute code, after try and catch, regardless of the result.
When an error occurs, JavaScript will normally stop, and generate an error message. Use the throw statement to create a custom error (throw an exception). If you use throw together with try and catch, you can control program flow and generate custom error messages.


# Error Types
Besides the generic Error constructor, there are seven other core error constructors in JavaScript. For client-side exceptions, see Exception Handling Statements.

EvalError
>  Creates an instance representing an error that occurs regarding the global function eval().

InternalError
>  Creates an instance representing an error that occurs when an internal error in the JavaScript engine is thrown. E.g. "too much recursion".

RangeError 
> Creates an instance representing an error that occurs when a numeric variable or parameter is outside of its valid range.

ReferenceError 
>  Creates an instance representing an error that occurs when dereferencing an invalid reference.

SyntaxError 
> Creates an instance representing a syntax error that occurs while parsing code in eval().
TypeError - Creates an instance representing an error that occurs when a variable or parameter is not of a valid type.
URIError - Creates an instance representing an error that occurs when encodeURI() or decodeURI() are passed invalid parameters.  


Breakpoints: 
Query Strings: 

Dev Tools
Firefox Dev Tools: 

Chrome Dev Tools: 
Chrome JS Developer tools: cmd + option + i
Chrome JS Console: cmd + option + j

VsCode Dev Tools: ← breakpoints, more tricks, debugging etc 
