# Introduction
MDM provides a few User API Endpoints for getting or updating its Users. 

# Responses
The MDM User API has the following JSON object responses:
* UserWithRoles
    * **id**: the ID assigned to the user by the identity Provider.
    * **login**: the user's login/username.
    * **email**: the user's email.
    * **langKey**: the key which represents the user's preferred language.
    * **welcomeDialogDeactivated**: whether or not the user wants to see the welcome dialog.
    * **roles**: the roles the user has.

# Endpoints
MDM has the following User API endpoints:

## PATCH request to /api/users/deactivatedWelcomeDialog
This request takes a boolean request parameter and uses this parameter to set whether or not the welcome dialog you see when you are logged in to certain parts of the MDM App should continue to be shown the next time you log in.

It is only accessible to users with one of the following roles:
* ROLE_ADMIN
* ROLE_DATA_PROVIDER
* ROLE_PUBLISHER

## GET request to /api/users/{USERNAME}/public
This request returns the UsersWithRole response object for the user with the {USERNAME} username or a 404 response.

It is only accessible to users with one of the following roles:
* ROLE_ADMIN
* ROLE_DATA_PROVIDER
* ROLE_PUBLISHER

## GET request to /api/users/findUserWithRole
This request take a "login/username" and a "role" request parameter. It returns the user with the username equal to the "login/username" parameter and is part of the role which is equal to the "role" parameter or a 404.

It is only accessible to users with one of the following roles:
* ROLE_ADMIN
* ROLE_DATA_PROVIDER
* ROLE_PUBLISHER