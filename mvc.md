
MVC: Model View Controller: 

Todo List App example: (the point is they are separate model and view and something that mediates between the two) 
Model: the JavaScript array containing the “to do’s”
View: the li HTML items listed out  

Controller: Decision make/glue between the model and the view. 
Updates the view when the model changes. 
Updates the model when the user manipulates the view. 

One way data binding: Updates the view when the model changes. 
Two way data binding: When the user interacts with the page and it updates the underlying data under the hood. 

React: one way data binding (can do two way but needs extra features on event listeners)
Angular/Vue: two way data binding out of the box. 

(in relation to front end frameworks) 
Route: maps a URL to a view and a controller. 

State: is all the data associated with your application at that point in time. 

.this → “this” corresponds to the instance of the Component. Components can be used multiple times and would each have their own corresponding “this” its in reference to one specific instance of the component. 