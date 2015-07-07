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
To accept trans-cell token, configuration ("external cell", "relation", "external role"...etc) is required.
To accept trans-cell token issued by the different server, X509 certificate need to be signed by same CA.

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

To the token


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
* Exchange trans-cell token to cell local token.
* Refresh token.

######Note

**Account**

If Account/Password authentication fails, authentiation request for the account will be locked for 1 second.If authentication is requested while account is locked, error will be returned and lock period will be extend for 1 second.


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
|Authorization|Specify authorization method in OAuth2.0.|Basic{String}|No|If following values are set, the request is processed as schema authentication<br>|{{URL encoded application cell URL of schema authentication source}:{token which issued by schema authentication soure}}

#####Request Body

######Format for Account Authentication
JSON


|Property Name|Description|Value|Required|Notes|
|:------------|:----------|:-------|:----|:----|


#####Example
```JSON

```

######Format for Account Authentication
JSON


|Property Name|Description|Value|Required|Notes|
|:------------|:----------|:-------|:----|:----|


#####Example
```JSON

```

######Format for Exchanging Access Token
JSON


|Property Name|Description|Value|Required|Notes|
|:------------|:----------|:-------|:----|:----|


#####Example
```JSON

```

######Format for Refreshing Access Token
JSON


|Property Name|Description|Value|Required|Notes|
|:------------|:----------|:-------|:----|:----|


#####Example
```JSON

```




###Response

#####Status Code
200

In case of error, please check following page.

[Error](https://github.com/personium/io/wiki/Error)


#####Response Header

|Header Name|Description|Notes|
|:----------|:----------|:----|
|Content-Type|Content type of response||


#####Response Body

######Format
JSON

In response we get JSON Object, the JSON object is a defined object (sub-objects), the corresponding value of the type and Name (key) is as follows:

|Object|Name(key)|Type|Value|
|:-----|:--------|:---|:----|


######Example
```Javascript

```

##<a name="authorizationendpoint">Authorization Endpoint

###Overview
