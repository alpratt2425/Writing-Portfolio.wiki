<br /> 
This guide provides instructions for creating a new route for LogStream events. 


***

### Create a New Route

**a.** Log into Cribl's LogStream (2.2) and navigate to the _Worker Groups_ tab.

**b.** Click on the _Routes_ tab to add and view current routes. 

**c.** Determine where the new route should be inserted: 

   1. Click the _+Add Route_ button to insert a new route to the end of the group. 
 
**_OR_**

   1. Click on the ellipses to the right of a current route.
   2. Select the appropriate response: _Insert Route Above_ or _Insert Route Below_.

<br /> 

**d.** Complete the following fields to identify the route: 

1. **Route Name:**  Add a unique, descriptive name for the route.

2. **Filter:**  Ensure this field is set to _true_. 

3.  **Pipeline:** Select _passthru_ from the dropdown menu.

4. **Description:** Describe what the route does with a brief note.

5. **Final:** Set toggle button to _Yes_ to assure the matching events continue through other routes. 
   * If the _Final_ toggle is not set to _Yes_, the original events will continue through the route table, and the event will not be altered with the new route.  

<br /> 

**e.** Click on the _Save_ button at the bottom of the group to save the new route. 

**f.** Commit the changes to the event. 

   1. Click on the _Commit Logs_ button and 
   2. Enter a commit message to identify a new route was added. 
   3. Click on the Commit button. 
      * A _commit successful_ message will appear at the top of the page after it has been committed.

**g.** Click on the _Deploy Logs_ button then select _Yes_ in the pop up box to finalize deployment.
   * A _Success!_ message will appear at the top of the page once complete. 


***
