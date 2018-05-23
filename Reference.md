Define: PWA,

CDN - content delivery network


Headless browsers are a web browser without a graphical user interface that can be controlled from a command line interface programmatically for the purpose of web page automation (e.g., functional testing, scraping, unit testing, etc.). Think of headless browsers as a browser that you can run from the command line that can retrieve and traverse web pages.

Single Page Application(SPA) -  For a given piece of content, sending only data is faster than sending entire HTML pages. The client can swap in content instantly without having to ever refresh the browser window (thus the term “Single Page App”). 

Cons: The initial load takes longer since the “data to HTML” codebase can grow quite large. You now need a place to store and manage the data on the client too, in case you want to cache it or inspect it. More is happening on the client side and can increase the complexity. 

Design Patterns: Patterns are formalized best practices that the programmer can use to solve common problems when designing an application or system. It is a description or template for how to solve a problem that can be used in many different situations. Not a finished design that can be transformed directly into source or machine code. 

Example: Accumulator Pattern: define the variable, iterate over the array, return the variable. 

RegEx
Guide: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions 

# Bits/Binary

Bits are any kind of two-valued things, usually described as zeros and ones. Inside the computer, they take forms such as a high or low electrical charge, a strong or weak signal, or a shiny or dull spot on the surface of a CD. Any piece of discrete information can be reduced to a sequence of zeros and ones and thus represented in bits.

For example, we can express the number 13 in bits. It works the same way as a decimal number, but instead of 10 different digits, you have only 2, and the weight of each increases by a factor of 2 from right to left. Here are the bits that make up the number 13, with the weights of the digits shown below them:

   0   0   0   0   1   1   0   1 ← number trying to get (13) 
 128  64  32  16   8   4   2   1 ← binary digits (Similarly, given 64 binary digits, you can represent 264 different numbers, which is about 18 quintillion (an 18 with 18 zeros after it). That’s a lot.)

So that’s the binary number 00001101. Its non-zero digits stand for 8, 4, and 1, and add up to 13.

For non-whole numbers js can store up to 15 zeros for decimals. 


# HTTP/Routing
HTTP: Hypertext Transfer Protocol: HTTP is the underlying protocol used by the World Wide Web and this protocol defines how messages are formatted and transmitted, and what actions Web servers and browsers should take in response to various commands.

For example, when you enter a URL in your browser, this actually sends an HTTP command to the Web server directing it to fetch and transmit the requested Web page. The other main standard that controls how the World Wide Web works is HTML, which covers how Web pages are formatted and displayed.

HTTPS - Hypertext Transfer Protocol (Secure):  The 'S' stands for 'Secure'. It means all communications between your browser and the website are encrypted.

#GraphQL
GraphQL is all about data communication. You have a client and a server and both of them need to talk with each other. The client needs to tell the server what data it needs, and the server needs to fulfill this client’s data requirement with actual data. GraphQL steps into the middle of this communication.



Define Mutable/immutable and Temporal Dead Zone: 


