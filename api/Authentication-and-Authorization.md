##<a name="overview">Overview

Personium.io uses the OAuth2 Authorization Framework, the industry standard, to allow many types of application to access resources on personium.io in secure way. Currently, personium.io supports 2 types of grant "Resouce Owner Password Credentials Grant" and "Implicit Grant".

Also, personium.io specifies two types of access token to achieve authorization based on the trust between cells.

* **cell local token**, used for accessing cell which issued the token.  
* **trans-cell token**, used for sending other cell to obtain cell local token of the cell.


##<a name="Client Registration">Client Registration & Authentication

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

#####3. Retrieve client authentication information when required.

* Send authentication requests to [the token endpoint](#tokenendpoint) of the application cell with created account.
* "client secret", used in [Resouce Owner Password Credentials Grant]() is the token in response body.
* "client id" is the URL of the application cell.

##<a name="ropc">Resouce Owner Password Credentials Grant

client send requests to [the token endpoint](#tokenendpoint) of the cell which contain the resource with following.
* Username and Password of the account used for authentication,in the request body.
* Client authentication information with Authorization header or in request body.

As a response, Access Token with refresh token will be returned.

##<a name="implicit">Implicit Grant

```text
+----------+
| Resource |
|  Owner   |
|          |
+----------+
     ^
     |
    (B)
+----|-----+          Client Identifier     +---------------+
|         -+----(A)-- & Redirection URI --->|               |
|  User-   |                                | Authorization |
|  Agent  -|----(B)-- User authenticates -->|     Server    |
|          |                                |               |
|          |<---(C)--- Redirection URI ----<|               |
|          |          with Access Token     +---------------+
|          |            in Fragment
|          |                                +---------------+
|          |----(D)--- Redirection URI ---->|   Web-Hosted  |
|          |          without Fragment      |     Client    |
|          |                                |    Resource   |
|     (F)  |<---(E)------- Script ---------<|               |
|          |                                +---------------+
+-|--------+
  |    |
 (A)  (G) Access Token
  |    |
  ^    v
+---------+
|         |
|  Client |
|         |
+---------+

Note: The lines illustrating steps (A) and (B) are broken into two
parts as they pass through the user-agent.

Figure 4: Implicit Grant Flow

https://tools.ietf.org/html/rfc6749#section-4.2

```

The flow illustrated in Figure 4 includes the following steps:

(A)  The client initiates the flow by directing the resource owner's
     user-agent to the authorization endpoint.  The client includes
     its client identifier, requested scope, local state, and a
     redirection URI to which the authorization server will send the
     user-agent back once access is granted (or denied).

(B)  The authorization server authenticates the resource owner (via
     the user-agent) and establishes whether the resource owner
     grants or denies the client's access request.

(C)  Assuming the resource owner grants access, the authorization
     server redirects the user-agent back to the client using the
     redirection URI provided earlier.  The redirection URI includes
     the access token in the URI fragment.

(D)  The user-agent follows the redirection instructions by making a
     request to the web-hosted client resource (which does not
     include the fragment per [RFC2616]).  The user-agent retains the
     fragment information locally.

(E)  The web-hosted client resource returns a web page (typically an
     HTML document with an embedded script) capable of accessing the
     full redirection URI including the fragment retained by the
     user-agent, and extracting the access token (and other
     parameters) contained in the fragment.

(F)  The user-agent executes the script provided by the web-hosted
     client resource locally, which extracts the access token.

(G)  The user-agent passes the access token to the client.

##<a name="refresh">Refresh Token




##<a name="tokenendpoint">Token Endpoint

###Overview
This endpoint is used for following purpose.

* Exchange authorization grant for an access token.(Resource Owner password Credentials Grant)
* Refresh Access Token.

Following are valid to exchange for  access token in personium.io.

**Account and Password**

If Account/Password authentication fails, authentiation request for the account will be locked for 1 second.If authentication is requested while account is locked, error will be returned and lock period will be extend for 1 second.

**Trans-cell Token**

This is extended specification in personium.io.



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
