There are multiple components in this app one for creating new data, one for reading data for the database, one for updating data in the database and another for rolling stats for a character.

The app.component is the home page visible form all other components and allows the user to travers form any page to any other 

All components utilize methods from the service.ts. They create instances of the service and call the method through that

The first component is the first "page" the user will see. They will be met with a from asking them to fill in data needed for a character and a save button at the bottom 