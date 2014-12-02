# Architecture of WebHooked

## Models

##### App

This model will represent the apps which are deploy-able.

##### Deployment-Log

This model will represent the individual logs of respective app deployment.
This may become the sub-model for the app model.

## APIs

There will be two exposed APIs
* webapps
* deploy

## Authorization

Authorization will be based on access token with associated permission levels.

## Internals 