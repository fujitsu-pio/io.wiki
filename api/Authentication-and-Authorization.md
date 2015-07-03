##<a name="overview">Overview

Personium.io use the OAuth2 Authorization Framework, the industry standard, to allow many types of application to access resources on personium.io in secure way. Personium.io privide 2 types of grant "Resouce Owner Password Credentials Grant" and "Implicit Grant" and endpoints required for these grant types.

Also, in some part, personium.io specify extensions to achieve
authorization based on the trust between cells( For example, cell local token and trans-cell acceess) but basic idea is on OAuth2.0.


##<a name="ropc">Resouce Owner Password Credentials Grant

Below is the flow defined in RFC6749.
In personium.io, [Token Endpoint](#tokenendpoint) exists on each cells you created.


```text
+----------+
| Resource |
|  Owner   |
|          |
+----------+
     v
     |    Resource Owner
    (A) Password Credentials
     |
     v
+---------+                                  +---------------+
|         |>--(B)---- Resource Owner ------->|               |
|         |         Password Credentials     | Authorization |
| Client  |                                  |     Server    |
|         |<--(C)---- Access Token ---------<|               |
|         |    (w/ Optional Refresh Token)   |               |
+---------+                                  +---------------+

Figure 5: Resource Owner Password Credentials Flow


   (A)  The resource owner provides the client with its username and
        password.

   (B)  The client requests an access token from the authorization
        server's token endpoint by including the credentials received
        from the resource owner.  When making the request, the client
        authenticates with the authorization server.

   (C)  The authorization server authenticates the client and validates
        the resource owner credentials, and if valid, issues an access
        token.

https://tools.ietf.org/html/rfc6749#section-4.3
```



##<a name="implicit">Implicit Grant

Below is the flow defined in RFC6749.
In personium.io,[Authorization Endpoint](#authorizationendpoint) and [Token Endpoint](#tokenendpoint) exists on each cells you created.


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

https://tools.ietf.org/html/rfc6749#section-4.2

```


##<a name="endpoints">Endpoints


###<a name="tokenendpoint">Token Endpoint

###Overview

* Exchange authorization grant (authenticate an account or using token) for an access token.
* Refresh Access Token

2 types of access token are obtainable in this endpoint.

* cell local token, used for accessing cell which issued the token.  
* trans-cell token, used for sending other cell to obtain cell local token of the cell.

Also, the endpoint provides 3 methods to obtain an access token.


#####Account Authentication
Specify an account and authenticate with the password of the account and obtain access token.

If authentication fails, authentiation request for the account will be locked for 1 second.If authentication is requested while account is locked, error will be returned and lock period will be extend for 1 second.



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

###<a name="authorizationendpoint">Authorization Endpoint

###Overview
