Test Driven Development
TDD (Test Driven Development) & Red/Green Refactoring: software development process where the developer writes an (initially failing) automated test case that defines the desired improvement or new functionality, then producing the minimum amount of code needed to pass that test. Unit testing refers to testing an isolated part of the application while integration testing refers to multiple components.

TDD is Test Driven Development 
BDD is Behaviour Driven Development.

End to End Testing vs Unit Testing:
End to End testing is slow on purpose and more expensive. Also known as: acceptance, GUI, integration and system testing. The other method is Unit testing which is faster and cheaper. End to End testing is at the top of the “testing” pyramid while Unit testing is at the bottom. 

Assert/Mocha/Chai/Cypress Libraries: Tools/Libraries and modules used to write unit tests on applications. 

Mocha: Library of code that runs the tests (installed already on Cypress) 
Chai: The assertion Library for Mocha (installed already on Cypress) 
Assert: default assertion library for Node.js

Describe: used to call the name of the function that will be tested. Note: # is always used when declaring a function with testing.
It: test description of the desired outcome of this test
deepEquals: this method can compare nested arrays of arbitrary depth
equals: equals can NOT compare nested arrays Note: assert.equal will NOT work with arrays (because they are stored in two different areas and are not equal to each other (indexes would be off)) →  instead use deepEqual
module.exports: contain the names of the functions that are being tested and essentially link the data.js and the test.data.js file.