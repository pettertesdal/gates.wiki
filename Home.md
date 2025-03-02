# Working on the project
I have quickly implemented a way to handle userrequests in the backend with a mockDatabase.

There is a new folder in `server/utils/mockDatabase/` it should contain the code for the mockdatabase.
In general the mockdatabase is just javascript that is exported around the application to connect the api-requests and give them some run-time memory to use instead of the database.

The `server/utils/mockDatabase/userRequest.ts` is a simple implementation of a userrequest table.
The functions that are marked with export are available within the whole application,