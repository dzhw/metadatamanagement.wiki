# Introduction
MDM uses a Drupal Identity Provider to authenticate and authorize users (via [OAuth2](https://oauth.net/2/) and [OpenID Connect](https://openid.net/connect/)). 

The Drupal Identity Provider also provides a User API which MDM will use to search for users when necessary (e.g. sending out emails to said users and updating if a user wants the welcome dialog should be shown or not).

# Setup
It is recommended that you use the Docker image for MDM since almost all configuration is already complete. If this is not possible, please follow the following steps:

## Drupal Setup
1. Download and install Drupal on your server/local machine. Drupal can be downloaded [here](https://www.drupal.org/download)
2. Download and add the Consumers extension. It can be downloaded [here](https://www.drupal.org/project/consumers)
3. Download and add the OpenAPI extension. It can be downloaded [here](https://www.drupal.org/project/openapi)
4. Download and add the Simple OAuth & OpenID Connect extension. It can be downloaded [here](https://www.drupal.org/project/simple_oauth)
5. Download and add the Simple OAuth Claims. It can be downloaded [here](https://www.drupal.org/project/simple_oauth_claims)

## Identity Provider Setup
1. Add the clients/consumers (two are recommended one for the frontend, one for the report task). The client/consumer administration path is {YOUR_SERVER}/admin/config/services/consumer
2. Add a "resource server" user with the Administrator role. (MDM will use this user to make API calls to Identity Provider). The people/users administration path is {YOUR_SERVER}/admin/people
3. Update the JSON:API Settings to "Accept all JSON:API create, read, update, and delete operations." (this allows for resource server to update the users). The JSON:API administration path is {YOUR_SERVER}/admin/config/services/jsonapi
4. Add the MDM roles to Identity Provider. The roles administration path is {YOUR_SERVER}/admin/people/roles. The following roles are needed:
    * ROLE_ADMIN
    * ROLE_USER
    * ROLE_PUBLISHER
    * ROLE_ANONYMOUS
    * ROLE_DATA_PROVIDER
    * ROLE_RELEASE_MANAGER
    * ROLE_TASK_USER
5. Add a "task report" user with the ROLE_TASK_USER role (This user will be used by the Report Task CLI tool). The people/users administration path is {YOUR_SERVER}/admin/people. 
6. (Optional) Add any extra languages you like. (**NOTE**: MDM currently only supports Germany and English.) The language administration path is {YOUR_SERVER}/admin/config/regional/language
7. Add all users who you would like to have access to MDM with their appropriate roles. The people/users administration path is {YOUR_SERVER}/admin/people. 

## MDM Setup
In order for MDM to know about the Identity Provider the following environmental endpoints will need to be set:
* **RESOURCE_SERVER_ISSUER_URI**: The root URI to the Identity Provider. **NOTE**: "/.well-known/openid-configuration" will be added to the provided URI in order to configure the OAuth2 and OpenID Connect settings.
* **USER_API_ENDPOINT**: The root URI to the User API endpoint. **NOTE**: MDM adds "/jsonapi/user/user" to the URI whenever it makes requests to the Identiy Provider User API endpoints.
* **USER_API_USERNAME**: The username of the "resource server" you created in the Identity Provider setup.
* **USER_API_PASSWORD**: The password of the "resource server" you created in the Identity Provider setup.
