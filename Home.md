Vitality Developers Wiki

## Structure

Frontend is provided by Nuxt.js SSG. Persistent data are stored at Amazon DynamoDB and its interface is AWS AppSync.

In the feature, Vitality will include multiple monitoring function with external APIs such as Fitbit and Toggl Track. In this functions, authentication information are stored in localStorage and the client just fetch data from Fitbit or Toggl Track directly without AWS backends.

## Persistant data interface

Vitality client fetch its persistant data from AWS AppSync by using GraphQL interface. The client library is AWS Amplify without scaffolding commands.

`schema.graphql` file is corresponding to the AppSync API for Vitality. `amplify codegen` subcommand generates functions for this. These are triggered by Actions of Vuex store mainly.



