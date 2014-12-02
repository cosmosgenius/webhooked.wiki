# Architecture of WebHooked

## Models

##### App

This model will represent the apps which are deploy-able.

######Model structure as a json :-
```
{
    id: webhooked,
    path: "/home/me/apps/webhooked",
    tasks: [
        "git pull",
        "npm install",
        "grunt test",
        ]
    access_tokens : [
            {
                id: 1,
                token : "FDE6784940CB49965CA2"
                permission : "r"
            }
        ]
}
```

##### Deployment-Log

This model will represent the individual logs of respective app deployment.
This may become the sub-model for the app model.

## APIs

There will be two exposed APIs
* webapps
* deploy

## Authorization

Authorization will be based on access token with associated permission.

## Internals 