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


Cypress
Docs→ https://docs.cypress.io/guides/overview/why-cypress.html 

Cypress: End to End testing tool that allows users to: setup, write and record tests. 
Cypress takes snapshots as your tests run. Simply hover over commands in the Command Log to see exactly what happened at each step. Cypress automatically reloads whenever you make changes to your tests. Ability to "debug" directly from familiar tools like Chrome DevTools better readable errors and stack traces make debugging lightning fast. Never add waits or sleeps to your tests. Cypress automatically waits for commands and assertions before moving on. No more async hell. (Cypress has Mocha/Chai built in as a dependency) 

Documentation: https://docs.cypress.io/guides/overview/why-cypress.html 


Setup/Run/Installation for running tests in Cypress: 

Reference Docs for Cypress: https://docs.cypress.io/guides/overview/why-cypress.html 

Npx is a tool to run scripts with npm: npx

npm init → This creates the package.json, but it might not actually be needed for Cypress, since no devDependencies are associated with Cypress. 
npm install cypress --save-dev→ This installs Cypress:
 creates the cypress.json
Cypress folder (with integration > example.spec.js ) 
(will add Cypress under devDependencies) 
Npx cypress open → Opens “Electron App/GUI” and “runs” all the tests. + folder and packages 
Npx cypress run → runs each test individually in the CLI. 


Sample Cypress Test Block & Structure: 

Describe “block” →  Name of the function to be tested? 
It “block” →  takes a “method” (usually .should)) that describes what the test is actually testing.

describe("Name of the Website to be tested ", function() {
  it("Description of what the function is testing for specifically", function() {
// visit only needs to established once per “page” 
    cy.visit("http://10.6.66.239:8080/"); ← via http-server/localhost
    cy.visit("/app"); ← via locally
  });
