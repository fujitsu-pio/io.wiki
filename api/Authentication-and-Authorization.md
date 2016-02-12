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
|grant_type|authentiation type|Yes|String|password<br>urn:x-dc1:oidc:google|
|username|name of the registered account|Yes(when grant_type=password)|String|name of the account|
|password|password of the registered account|Yes(when grant_type=password)|String|password of the account|
|id_token| Open ID Connect ID Token |Yes(when grant_type=urn:x-dc1:oidc:google)|JSON Web Token |JWT Formed ID Token|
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
#####Example (Open ID Connect(Google) Authentication )
```text
grant_type=urn:x-dc1:oidc:google&id_token=IDTOKEN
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

###Error Response

#####Status Code
|Status Code|Message|Description|
|:----------|:------|:----------|
|400|Bad Request|request was invlid|
|404|Not Found|Non-exsiting resource was specified|
|405|Method Not Allowed|requested method is not allowed|
|503|Service Unavailable|Server could not process the request.(multiple access etc.. )|

#####Status Code
|Status Code|Message|Description|
|:----------|:------|:----------|
|400|Bad Request|request was invalid|

##<a name="authorizationendpoint">Authorization Endpoint

###Overview