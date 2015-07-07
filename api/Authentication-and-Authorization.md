##<a name="overview">Overview
Personim.io usTo  the OAuth2 Authorization Framework, the industry standard, to allow many types of application to access resources on personium.io in secure way.

In addition, personium.io provide authorization flow based on the trust between cells.

##<a name="token type">Access Token Type
There are two types of access token. Trans-cell token is used for the authorization based on the trust between cells.

|Token Type|Description|Expire Date|Note|
|:---------|:----------|:---------|:---|
|Cell local Token|Token valid in the cell which issued the token.|1 hour||
|Trans-cell Token|Token valid in the target cell which is specified by the issued cell.|1 hour||
|Refresh Token|Token used for refreshing the token which already issued|24 hour||

######Note
* To accept trans-cell token, configuration ("external cell", "relation", "external role"...etc) is required.
* To accept trans-cell token issued by the different server, X509 certificate need to be signed by same CA as issued server.

##<a name="registration">Client Registration & Authentication

To initiate flow, Client registration is required for authenticate client.
For Resource Owner Password Credentials, it is possible to allow access from non-registered client.

Following steps are required to register client.

#####1. Create a cell used for client registration & authentication (application cell)
* Create a cell.
* Create an account used for client authentication in the cell.
* If client authentication level is "confidential", then create a roll which name is "confidentialClient" and box is "\__".

Create a Role used for client authentication in the cell and link to the account created.

#####2. Set client information and client authentication requirement level to the resource.
* Set URL of the application cell as schema to the box which is accessed from the client.
* Set client authentication requirement level to the resource. More details, see [ client authentication requirement level]().
* This cell can be same cell of the application cell or not.

#####3. Deploy HTML File (For Implicit Grant Only)
* Deploy HTML File with embedded Javascript which returns access token to the application cell.
  * URL of the HTML File is the "Redirection URI" which is used in the flow.

#####4. Retrieve client authentication information when required.

* Send authentication requests to the [token endpoint](#tokenendpoint) of the application cell with created account with following.
  * "client secret", used in [Resouce Owner Password Credentials Grant]() is the token in response body.
  * "client id" is the URL of the application cell.

##<a name="grant">Grant Flow

###<a name="ropc">Resouce Owner Password Credentials Grant

1.  Client send requests to the [token endpoint](#tokenendpoint) of the cell which contain the resource with following.
  * Username and Password of the account used for authentication,in the request body.
  *  Client authentication information with authorization header or in request body.

2. As a response, access token with refresh token will be returned.

###<a name="implicit">Implicit Grant

1. Browser send GET request to the [authorization endpoint](#authorizationendpoint) of the cell with redirect uri defined in [client registration](#registration) and required parameters.Then, endpoint returns HTML Page which contains the login form.
2. Resource owner provide account name and password to the form and press login. Then, the browser send POST request to the authorization endpoint.
   The endpoint returns redirection response to the redirect uri with access token in fragment.
3. Browser follows redirection and access to redirection uri and retrieve HTML with embedded script.
4. Browser execute embedded script and extract the token.

######Note
You can modify look & feel of the form by editing  core/src/main/resources/html/authform.html.

##<a name="refresh">Exchange Token
By Sending the trans-cell token to the [token endpoint](#tokenendpoint) of the target cell, the cell local token valid in the cell will be returned.


##<a name="refresh">Refresh Token
To refresh token, send refresh token to the [token endpoint](#tokenendpoint). Then, new token and refrsh token will be returned.
It is possible to refresh the token if access token is not expired.


##<a name="tokenendpoint">Token Endpoint

###Overview

* Exchange authorization grant(account,password) for a cell local token or a trans-cell token.(In Resource Owner password Credentials Grant)
  * If Account/Password authentication fails, authentiation request for the account will be locked for 1 second.If authentication is requested while account is locked, error will  be returned and lock period will be extend for 1 second.
  * If success, last logined date of the account wil be updated.


* Exchange between trans-cell token and cell local token.
* Refresh access token.

######Note
There are two options to specify client authentiation information.
* Specify in Authorization Header
* Specify in Request Body

If both are specified, specified Authorization Header will be prioritized.

###Requirements

None

###Request

#####Request URL
```URL
{Cell_name}/__auth
```

#####Method
POST

#####Request Query

No Request Query

#####Request Header

|Header Name|Description|Value|Required|Notes|
|:------|:---|:-----|:----|:---|
|Authorization|Specify client authentication information|Basic{String}|No|Base 64 Encoded value of {{URL encoded application cell URL of schema authentication source}:{token which issued by schema authentication soure}}|

#####Request Body

######Format for Exchanging Account & Password for an Access Token
x-www-form-urlencoded

|Property Name|Description|Required|Value Type|Valid value|
|:------------|:----------|:-------|:----|:----|
|grant_type|authentiation type|Yes|String|password|
|username|name of the registered account|Yes|String|name of the account|
|password|password of the registered account|Yes|String|password of the account|
|dc_target|By specifying the target of the trans-cell token, trans-cell token will be returned in response|No|String|URL of the target cell|
|client_id|specify client_id for client authentication|No|String|URL of the Application cell used for client authentiation|
|client_secret|specify client_secret for client authentiation|No|String|Token obtained from Application cell used for client authentiation|
|dc_owner||No|String|true|
|dc_cookie|Issue cookie valid in the issued cell. If dc_target is specified, this parameter will be ignored|No|String|true|


#####Example (without client authentication)
```text
grant_type=password&username=exampleuser&password=examplepassword
```

#####Example (with client authentiation)
```text
grant_type=password&username=pcsuser&password=pass&client_id=https://fqdn/appcellname/&client_secret=WjzDmvJSLvM9qVuJL1xxP6hSxt64HijoIea0P5R2CVloXJ2HEvEILl7UOtEtjSDdjlvyx9wrosPBhDRU97Qnn6EQIQ3MwaqtIx7HjuX36_ZBC6qxcgscCDmdtGb4nHgo
```
#####Example (issue trans-cell token)
```text
grant_type=password&username=exampleuser&password=examplepassword
```

#####Example (issue cookie)
```text
grant_type=password&username=exampleuser&password=examplepassword&dc_cookie=true
```



######Format for exchange between trans-cell token and cell local token
x-www-form-urlencoded

|Property Name|Description|Required|Value Type|Valid value|
|:------------|:----------|:-------|:----|:----|
|grant_type|authentiation type|Yes|String|urn:ietf:params:oauth:grant-type:saml2-bearer|
|assertion|access token |Yes|String|token|
|dc_target|By specifying the target of the trans-cell token, trans-cell token will be returned in response|No|String|URL of the target cell|
|client_id|specify client_id for client authentication|No|String|URL of the Application cell used for client authentiation|
|client_secret|specify client_secret for client authentiation|No|String|Token obtained from Application cell used for client authentiation|
|dc_cookie|Issue cookie valid in the issued cell. If dc_target is specified, this parameter will be ignored|No|String|true|

#####Example
```text
 grant_type=urn:ietf:params:oauth:grant-type:saml2-bearer&assertion=WjzDmvJSLvM9qVuJL1xxP6hSxt64HijoIea0P5R2CVloXJ2HEvEILl7UOtEtjSDdjlvyx9wrosPBhDRU97Qnn6EQIQ3MwaqtIx7HjuX36_ZBC6qxcgscCDmdtGb4nHgo
```

######Format for refreshing an access token
x-www-form-urlencoded


|Property Name|Description|Required|Value Type|Valid value|
|:------------|:----------|:-------|:----|:----|
|grant_type|authentiation type|Yes|String|refresh_token|
|refresh_token|access token |Yes|String|token|
|dc_target|By specifying the target of the trans-cell token, trans-cell token will be returned in response|No|String|URL of the target cell|
|dc_owner||No|String|true|
|dc_cookie|Issue cookie valid in the issued cell. If dc_target is specified, this parameter will be ignored|No|String|true|


#####Example
```JSON
 grant_type=refresh_token&refresh_token=RA~wywd2JVR4mMP-k-mmHG_B5iV_I7zAxxnpXtLscFmQq72YdecSCGDCNTUJokl4TOiDmgMLAOhviGo57--0J0xrY3mSfKQRBQYy8y641SQhyk6e_XS7K6FsSCYUTABc8T7xHPhZVW3On6FSsJUQ1YTfA
```




###Response

#####Status Code
200

#####Response Header

|Header Name|Description|Notes|
|:----------|:----------|:----|
|Content-Type|Content type of response|application/json|
|Set-Cookie|cookie authentication information|If dc_cookie is specified in request|

#####Response Body

######Format
JSON

|Name(key)|Description|Notes|
|:-----|:--------|:---|:----|
|token_type|Bearer||
|expires_in|Expiration date of the token|1 hour(3600 second)|
|refresh_token|Refresh Token|This is not included if dc_owner is specified in request|
|refresh_token_expires_in|Expiration date of refresh Token|24 hour(86400 second)<br>This is not included if dc_owner is specified in request|
|access_token|Refresh Token||
|dc_cookie_peer|cookie authentication value|This is included if dc_cookie is specified in request|

######Example
```Javascript
{
  "dc_cookie_peer":"a5fa1363-4ded-462d-be19-d0b4b17b924a",
  "token_type":"Bearer",
  "expires_in":3600,
  "refresh_token":"RA~wywd2JVR4mMP-k-mmHG_B5iV_I7zAxxnpXtLscFmQq72YdecSCGDCNTUJokl4TOiDmgMLAOhviGo57--0J0xrY3mSfKQRBQYy8y641SQhyk6e_XS7K6FsSCYUTABc8T7xHPhZVW3On6FSsJUQ1YTfA",
  "refresh_token_expires_in":86400,
  "access_token":"AA~WjzDmvJSLvM9qVuJL1xxP6hSxt64HijoIea0P5R2CVloXJ2HEvEILl7UOtEtjSDdjlvyx9wrosPBhDRU97Qnn6EQIQ3MwaqtIx7HjuX36_ZBC6qxcgscCDmdtGb4nHgo"
}
```

#####Error


##<a name="authorizationendpoint">Authorization Endpoint

###Overview
