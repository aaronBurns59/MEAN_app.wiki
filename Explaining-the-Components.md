There are multiple components in this app one for creating new data, one for reading data for the database, one for updating data in the database and another for rolling stats for a character.

The app.component is the home page visible form all other components and allows the user to travers form any page to any other 

All components utilize methods from the service.ts. They create instances of the service and call the method through that

The create component is the first "page" the user will see. They will be met with a from asking them to fill in data needed for a character and a save button at the bottom. Using the router buttons at the top of the page to the second page will show that your data is saved on the client and thus the server

The read component displays data from the database that was created in the create component. It also allows you to update and delete posts written to the database via the update component.

The stats component allows the user to roll stats for there character they just created.



