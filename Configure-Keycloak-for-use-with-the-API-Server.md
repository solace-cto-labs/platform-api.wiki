# Configure Keycloak for use with the API Server

Steps to configure a keycloak realm to issue suitable tokens for the API Server.

## Create a new realm
![image](https://user-images.githubusercontent.com/3858485/116523509-358b8f00-a8ce-11eb-8f01-39e8821806e2.png)

## Configure Organizations - Add groups

Currently organizations are not propagated to the IdP. You need to add organizations manually. In Keycloak we use the groups concept to represent an organization.

The example below adds a `my-org` organization:

![image](https://user-images.githubusercontent.com/3858485/116524862-c747cc00-a8cf-11eb-9c8f-abe0bce3656a.png)

![image](https://user-images.githubusercontent.com/3858485/116524920-dd558c80-a8cf-11eb-8992-180bd98c0e4c.png)

## Add a user

First add a user, then on the newly created user set the password - 
![image](https://user-images.githubusercontent.com/3858485/116525193-2c9bbd00-a8d0-11eb-9dba-18b13b476023.png)

![image](https://user-images.githubusercontent.com/3858485/116525325-4e953f80-a8d0-11eb-9a39-41d570b0973f.png)

## Add client configuration for the API Server

Add a new client and set the callback url and web-origin (for CORS). Use the correct host name and port according to your deployment.

![image](https://user-images.githubusercontent.com/3858485/116525752-bea3c580-a8d0-11eb-9bf0-e4ad08d54397.png)

![image](https://user-images.githubusercontent.com/3858485/116525964-fdd21680-a8d0-11eb-999a-95c7456311a3.png)

## Add roles to the client

Now we need to add the roles (org-admin, platform-admin) to the client

![image](https://user-images.githubusercontent.com/3858485/116526248-4d184700-a8d1-11eb-8e0c-35c5e3407e36.png)

![image](https://user-images.githubusercontent.com/3858485/116527096-38887e80-a8d2-11eb-8b01-ed4c8c92485a.png)

![image](https://user-images.githubusercontent.com/3858485/116527183-50f89900-a8d2-11eb-9f38-4b546394b9a8.png)

## Add roles to user

Navigate to the user you created and switch to the role mappings tab - then in the "client roles" field select the name of the client you created (in the example `platform-api-server`).
This will load the roles and you can assign both of the roles created previously to the user

![image](https://user-images.githubusercontent.com/3858485/116527413-8b623600-a8d2-11eb-8831-88ad0aaecf9d.png)

![image](https://user-images.githubusercontent.com/3858485/116527637-d2502b80-a8d2-11eb-9d83-e59d33e08a1e.png)

## Add groups to user
Navigate to the user you created and switch to the groups tab.
Add the `my-org` group to the user:

![image](https://user-images.githubusercontent.com/3858485/116529497-f01e9000-a8d4-11eb-8719-4fe68aed2444.png)

## Add mappers to the client

The issued JWT token must include the roles and groups as well as the audience (`aud`) claim.
We need to set up mappers for these attributes.

![image](https://user-images.githubusercontent.com/3858485/116528266-88b41080-a8d3-11eb-9da2-5c51b2c04de2.png)

### Add groups (organizations) mapper

Click "Create" to add a new mapper. Set the new mapper up as follows:

![image](https://user-images.githubusercontent.com/3858485/116529175-8ef6bc80-a8d4-11eb-8a5a-a4664e71dbc9.png)




