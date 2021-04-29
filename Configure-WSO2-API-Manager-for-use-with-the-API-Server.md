# Configure WSO2 API Manager for use with the API Server

## Add roles

Navigate to "Users and Roles" -> "Add". Then click "Add new role".
Add both `org-admin` and `platform-admin` roles.
![image](https://user-images.githubusercontent.com/3858485/116538445-717b2000-a8df-11eb-89b1-9b310968af2a.png)

![image](https://user-images.githubusercontent.com/3858485/116538627-adae8080-a8df-11eb-8b50-0af81678d367.png)

![image](https://user-images.githubusercontent.com/3858485/116538736-d3d42080-a8df-11eb-8a29-364ab31f4bb4.png)

## Add user

Navigate to "Users and Roles" -> "Add". Then click "Add new user".

![image](https://user-images.githubusercontent.com/3858485/116539144-5a88fd80-a8e0-11eb-8272-13eb7a2a3332.png)

In the next step associate roles with the user as required

![image](https://user-images.githubusercontent.com/3858485/116539257-7e4c4380-a8e0-11eb-8f47-2f25859eca10.png)

## Add organization association(s)

We will use the `organization` attribute of the user profile to store organization membership. The API Server expects a list of orgs separated by space character.

Once the user is created click "User Profile" on your user's entry in the list and click to edit the `default` profile.
Add e.g. "my-org" to the `organization` attribute:

![image](https://user-images.githubusercontent.com/3858485/116539439-b5baf000-a8e0-11eb-93ef-0c19914b70c8.png)

![image](https://user-images.githubusercontent.com/3858485/116539654-05012080-a8e1-11eb-89b9-723defe138d0.png)

## Configure OpenId Scope for organization
This is necessary so the `organization` attribute of the user profile is included in the JWT

Navigate to "OICD Scope" -> "Add". Set scope name to `organization` and then "Add OIDC Claim"
![image](https://user-images.githubusercontent.com/3858485/116539946-6f19c580-a8e1-11eb-856f-aadf1477d551.png)

Select `organization` from the drop down list then click "Finish":
![image](https://user-images.githubusercontent.com/3858485/116540173-b4d68e00-a8e1-11eb-8e29-2e5fb643464a.png)

## Configure Service Provider for the API Server

Navigate to "Service Provider" -> "Add", add a name and register the provider:
![image](https://user-images.githubusercontent.com/3858485/116540440-0ed75380-a8e2-11eb-8166-fc9674b6a909.png)

Then edit your service provider selecting it in "Service Provider" -> "List"
![image](https://user-images.githubusercontent.com/3858485/116540542-35958a00-a8e2-11eb-85bf-0c9f1d939dad.png)

### Claim Configuration
Ensure the "Claim Configuration" looks similar: 
![image](https://user-images.githubusercontent.com/3858485/116552885-73e67580-a8f1-11eb-8ba7-304e4b40c122.png)

### OAuth/OpenID Connect Configuration

Open the section "Inbound Authentication Configuration" sub section "OAuth/OpenID Connect Configuration" and click "Edit":

![image](https://user-images.githubusercontent.com/3858485/116553584-32a29580-a8f2-11eb-9b74-4b29b442b71e.png)

Ensure you set the correct callback url. This depends on your deployment and how your client app authorizes users and obtains tokens

![image](https://user-images.githubusercontent.com/3858485/116553908-84e3b680-a8f2-11eb-96fe-19987e429d39.png)

Also make sure the service provider is issuing JWT and that you add an audience claim. If disabled - enable the "Role based scope validator"

![image](https://user-images.githubusercontent.com/3858485/116554183-ce340600-a8f2-11eb-9e01-8e5665283fef.png)

## Obtaining a JWT Token

The tokens must be requested with the "openid" and "organization" scope. The latter is required so that the organization attribute of the user is included in the tokens.

## Example JWT 

The payload section of a JWT obtained from WSO2 that contains all required attributes will look similar to this:
```
{
  "sub": "harry",
  "aut": "APPLICATION_USER",
  "iss": "https://localhost:9443/oauth2/token",
  "groups": [
    "org-admin",
    "Internal/everyone",
    "platform-admin"
  ],
  "given_name": "Harry",
  "aud": [
    "hTa_o_7z2lBYrELD9cm3lvVK9IMa",
    "platform-api-server"
  ],
  "upn": "harry",
  "nbf": 1619702089,
  "azp": "hTa_o_7z2lBYrELD9cm3lvVK9IMa",
  "scope": "openid organization",
  "organization": "my-org",
  "exp": 1619705689,
  "iat": 1619702089,
  "family_name": "H",
  "jti": "f30911fa-6675-4f30-8d47-19fb3e791888",
  "email": "harry@email.com"
}
```
 
# Configure the API Server

## Properties for claim and username extraction:

```
AUTH_EXTRACTION_USER_PRINCIPAL=$.upn
```
Will evaluate to "harry" given the JWT example above.

```
AUTH_EXTRACTION_ORGS=$.organization
```
Will evaluate to
```
my-org
```

```
AUTH_EXTRACTION_ROLES=$.groups
```
Will evaluate to
```
[
    "org-admin",
    "Internal/everyone",
    "platform-admin"
  ]
```
## Properties for JWT verification

```
AUTH_VERIFICATION_AUD=platform-api-server
```
Must match the `aud` property in the JWT token - see example above

```
AUTH_VERIFICATION_ISSUER=https://localhost:9443/oauth2/token
```
The URL of your wso2 realm.

``` 
AUTH_VERIFICATION_KEY=/Users/swenhelge/platform-api-tmp/wso2-key.pem
```
The location of public key used by keycloak - you need to download it from the "Realm Settings" in keycloak:
![image](https://user-images.githubusercontent.com/3858485/116533161-f4e54300-a8d8-11eb-92d9-8a0544e5cd81.png) 

## Set the OpenId Connect Discovery URL

Will be in the format below. Replace host, port and realm (`apim-connector` in the example below) with the correct values for your deployment:
```
AUTH_DISCOVERY_OIDC_URL=https://ec2.eu-central.compute.amazonaws.com:9443/oauth2/oidcdiscovery/.well-known/openid-configuration
```


