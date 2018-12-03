The server is in a separate sub folder of the app which contains all the code that interacts with the Mongo server using Express and models, schema and http functions that create, update, read and delete from the the database.  Schema are predefined models that the app will use to work with data from the client webpage and the database.  They are used in the data handling http functions like GET, POST, PUT etc..

http is essential for this app to function the web page must be able to communicate with the database in all of the components and the server functions.

The functions operate on the server side of the app, all the changes to the client side of the app happens in the service.ts file which methods from are called in each components .ts.

