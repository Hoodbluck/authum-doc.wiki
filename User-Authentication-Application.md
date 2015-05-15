## Actions
### User Registration
A user can register to "Cantaloupe" to start authenticating through the service.

**1. Register user**
```
POST /user
```
**Parameters**

Parameter | Type   | Content
---       | ---    | ---
`user`    | `json` | See the [[Models]] page for our Model structures

### User Authentication Response
When an authentication is requested to the user, it can be responded (confirmed or declined) or time out.

**1. Respond user authentication request**
```
POST /user/authenticate
```
**Parameters**
## Events
### User Authentication Requested
When a user attempts to sign in to a Registered Application through "Cantaloupe", the service will prompt the user for authentication.

**1. Request model**