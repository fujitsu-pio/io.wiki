
* [Obtain Access Token](#token)
* [Obtain Authorization](#authorization)


##<a name="token">Obtain Access Token

###Overview

Provide "OAuth2.0" Token endpoint" to exchange authorization grant (authenticate an account or using token) for an access token.

2 types of access token are obtainable in this endpoint.

* cell local token, used for accessing cell which issued the token.  
* trans-cell token, used for sending other cell to obtain cell local token of the cell.

Also, the endpoint provides 3 methods to obtain an access token.

#####Account Authentication
Specify an account and authenticate with the password of the account and obtain cell local token or trans-cell token.

If authentication fails, authentiation request for the account will be locked for 1 second.If authentication is requested while account is locked, error will be returned and lock period will be extend for 1 second.


#####Exchange Access Token
Exchange Trans-cell token to the cell local token.

#####Refresh Access Token
Refresh cell Local token and obtain cell local token.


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




#####CURL Example
```shell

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

##<a name="authorization">Obtain Authorization

###Overview
Provide "OAuth2.0 Authorization Endpoint" to obtain authorization. This API is used for "OAuth2.0" Implicit flow".
