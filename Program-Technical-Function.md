# Program Technical Function

 The application was created with JavaScript and minimal use of JS libraries to provide some Node-like functionality. There are seven JS scripts, their function as described below.
1. App.js
Sets up a brand new Todo list. 
2. Controller.js
Takes a model and view and acts as the controller between them.
3. Helpers.js
Global NodeList helpers.
4. Model.js
Creates a new Model instance and hooks up the storage also creates a new todo model.
Finds and returns a model in storage. If no query is given it'll simply return everything. If you pass in a string or number it'll look that up as the ID of the model to find. Lastly, you can pass it an object to match against. Updates a model by giving it an ID, data to update, and a callback to fire when the update is complete. Removes a model from storage and can remove ALL data from storage. Returns a count of all todos in the model.
   
5. Store.js
Creates a new client side storage object and will create an empty collection if no collection already exists. Finds items based on a query given as a JS object. Will retrieve all data from the collection. Will save the given data to the DB. If no item exists it will create a new item, otherwise it'll simply update an existing item's properties. Will remove an item from the Store based on its ID. Will drop all storage and start fresh.
6. Template.js
Sets up defaults for all the Template methods such as a default template. Creates an <li> HTML string and returns it for placement in your app. Displays a counter of how many to dos are left to complete. Updates the text within the "Clear completed" button. 
7. View.js
View abstracts away the browser's DOM completely. 
It has two simple entry points:
   - bind(eventName, handler)
    Takes a todo application event and registers the handler.
   - render(command, parameterObject)
    Renders the given command with the options.

## Systemic Overview

The overall program flow is show below.

![Systemic Overview](https://github.com/m1zar/oc.proj8.todo/blob/master/documentation/images/2.png)

The Controller link the View to the Model and the Model updates to the View.