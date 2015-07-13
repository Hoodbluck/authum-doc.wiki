The **Third-Party service** provides the core functionality (application registering, user authentication request, etc.) for subscribing third-party applications.

## Application Registration
Third-party applications, such as a web or mobile application can register through "Cantaloupe" and enable authentication through the service.

**1. Register application**
```
POST /application
```
**Parameters**
## User Authentication Request
When a user attempts to sign in to a Registered Application through "Cantaloupe", the application will request to the service, which will prompt the user for authentication.

**1. Request user authentication**
```
POST /application/{applicationId}/authorize
```
**Parameters**
## Application Unregistration
An application can unregister from the service to stop providing "Cantaloupe"-enabled authentication.

**1. Unregister application**
```
POST /application/{applicationId}/unregister
```
**Parameters**