Control Flow
Control Flow/Structures:
Control Structures are a way of controlling what statements are executed. We can execute statements "if" something happens. "If" something has not happened, we can do something "else". "While" something is happening, we can execute statements, or we can execute them "for" a specific number of iterations. 

Use if/else statements to conditionally execute code. 
Use while loops to conditionally repeat statements
 Use for loops to iterate a specific number of times. 


Synchronous programs with two lines of code for example; Line 2 cannot begin running until line 1 has finished executing. 
Asynchronous: programs can have two lines of code  where as an example line 1 schedules some task to be ran in the future but line 2 runs before the task is complete. Does this mean they "can" run at the same time or that you just choose when each runs independently? 

You can imagine as if you are eating at a sit-down restaurant. Other people order their food. You can also order your food. You don't have to wait for them to receive their food and finish eating before you order. Similarly, other people don't have to wait for you to get your food and finish eating before they can order. Everybody will get their food as soon as it is finished cooking. The sequence in which people receive their food is often correlated with the sequence in which they ordered food, but these sequences do not always have to be identical. For example, if you order a steak, and then I order a glass of water, I will likely receive my order first, since it typically doesn't take as much time to serve a glass of water as it does to prepare and serve a steak.

Note that asynchronous does not mean the same thing as concurrent or multi-threaded. JavaScript can have asynchronous code, but it is generally single-threaded. This is like a restaurant with a single worker who does all of the waiting and cooking. But if this worker works quickly enough and can switch between tasks efficiently enough, then the restaurant seemingly has multiple workers.

promise: the promise object represents the eventual completion or failure of an asynchronous operation and its resulting value. A promise is in one of three states:
pending: initial state neither fulfilled or rejected.
fulfilled/resolve: operation completed successfully
rejected: operation failed

async/await/defer: special syntax to work with promises

async: adding async before a function means the function will ALWAYS return a promise while wrapping no promises in it.
await: this keyword works ONLY inside async functions. This makes JavaScript wait until the promise settles and returns its result. Also await will NOT work in the top-level code. 

Together they provide a great framework to write asynchronous code that is easy both to read and write. With async/await we rarely need to write promise.then/catch, but we still shouldn’t forget that they are based on promises, because sometimes (e.g. in the outermost scope) we have to use these methods. Also Promise.all is a nice thing to wait for many tasks simultaneously.

Synchronous - You stay on the phone with him and wait while he is looking.
Asynchronous - You tell your friend to call you back once he has the information. Meanwhile, you can focus all of your attention on the other tasks you need to get done, like folding laundry and washing the dishes.

*** 




Sync/Async 
See Control Flow Notes or add these to that section? 
Synchronous → runs from top to bottom (example html/css) one line at a time! 
Asynchronous → the code can be potentially called in any order. 

Promise → a value that will be resolved in the future 

preload value of the <link> element rel attribute allows you to write declarative fetch requests in your HTML <head>, specifying resources that your pages will need very soon after loading, which you therefore want to start preloading early in the lifecycle of a page load, before the browser's main rendering machinery kicks in. This ensures that they are made available earlier and are less likely to block the page's first render, leading to performance improvements.

https://developer.mozilla.org/en-US/docs/Web/HTML/Preloading_content 