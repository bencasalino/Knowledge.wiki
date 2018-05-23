Sync/Async 
See Control Flow Notes or add these to that section? 
Synchronous → runs from top to bottom (example html/css) one line at a time! 
Asynchronous → the code can be potentially called in any order. 

Promise → a value that will be resolved in the future 

preload value of the <link> element rel attribute allows you to write declarative fetch requests in your HTML <head>, specifying resources that your pages will need very soon after loading, which you therefore want to start preloading early in the lifecycle of a page load, before the browser's main rendering machinery kicks in. This ensures that they are made available earlier and are less likely to block the page's first render, leading to performance improvements.

https://developer.mozilla.org/en-US/docs/Web/HTML/Preloading_content 