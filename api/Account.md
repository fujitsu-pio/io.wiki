* [Create Account](#create)
* [Retrieve Account](#retrieve)
* [Search Account](#search)
* [Update Account](#update)
* [Delete Account](#delete)
* [Change Password](#changepw)
* [Account Privilege Promotion](#privilegepromotion)

##<a name="create">Create  Account



###Overview


Create a new Account.

######Notes

* Content-Type header is treated as application/json. Request body is accepted only in json format.
* Content-Type header of the response is always application/json. The response body appears in json format.
* If you specify an atom as a $format query option, correctness of the response is not confirmed.

###Requirements

##### Privilege

auth

###Request

#####Request URL
```URL
/{Cell_name}/__ctl/Account
```

#####Method
POST

#####Request Query

|Query Name|Description|Value|Required|Notes|
|:------|:---|:-----|:----|:---|
|dc_cookie_peer|Authenticate with cookie|Value of 'dc_cookie_peer' returned from Authentication API|No|Invalid when specified Authentication header|

#####Request Header

|Header Name|Description|Value|Required|Notes|
|:------|:---|:-----|:----|:---|
|X-HTTP-Method-Override|Overrides method|Any|No|If this value is specified at the time of the request in the POST method, the specified value is used as a method|
|X-Override|Overrides Header|${Name of the header to override}:${value}|No|Overrides the value of the HTTP header.If you want to override multiple headers, specify multiple X-Override.|
|X-Dc-RequestKey|Value of RequestKey field to be output to the event log|Alphanumeric characters: up to 128, _ (underscore), and - (hyphen)|No|If not specified then set 'PCS-${UNIX Time}'|
|Content-Type|Specifies the format of the request body|application/json|No|Default is [application/json]|
|Accept|Specifies the format of the response body|application/json|No|Default is [application/json]|
|Authorization|Specified when use Token Authentication <br>or Basic Authentication|Bearer {Token Value}<br>Basic {Basic Credential}|No|{Token Value} is obtained from Authentication API <br>{Basic Credential} is specified with Account name and password encoded in BASE64 |
|X-Dc-Credential|Specifies the password used in Authentication API|String|Yes|Number of characters: 6-32<br>Character type: alphanumeric characters, - (hyphen) and _ (underscore)|

#####Request Body

######Format
JSON


|Property Name|Description|Value|Required|Notes|
|:------------|:----------|:-------|:----|:----|
|Name|Account Name|Number of digits: 1-128<br>Character types: a single-byte alphanumeric characters, \-(hyphen characters),\_(underscore characters)<br>First character must not be "\_" or ":|Yes||
|Type|Type of Accout|`basic`(Authenticated by ID/PW)<br>`oidc:google`(Authenticated by Google Open ID Connect) ,<br>or multiple values be separeted by __space__  |No|Default is `basic`.<br> |
|LastAuthenticated|The time of last logged in|The Format is  /Date({Long type timestamp})/<br>The valid {Long type timestamp} value is from -6847804800000(1753-01-01T00:00:00.000Z) to 253402300799999(9999-12-31T23:59:59.999Z)|No|Default is null|


#####Example
```shell
{
  "Name": "hanako"
}
```

#####CURL Example
```Javascript
curl 'https://fqdn/cellname/__ctl/Account' -X POST -v -i -k \
-d '{"Name":"hanako"}' \
-H 'X-Dc-Credential:password' \
-H 'Content-Type: application/json'

```

###Response

#####Status Code
201

In case of error, please check following page.

[Error](https://github.com/personium/io/wiki/Error)


#####Response Header

|Header Name|Description|Notes|
|:----------|:----------|:----|
|Content-Type|Content type of response||
|Location|URL of created resource||
|DataServiceVersion|OData Version||
|ETag|Version of resource||
|Access-Control-Allow-Origin|Header to allow CORS|Value is "*"|
|X-Dc-Version|API version||


#####Response Body

######Format
JSON

In response we get JSON Object, the JSON object is a defined object (sub-objects), the corresponding value of the type and Name (key) is as follows:

|Object|Name(key)|Type|Value|
|:-----|:--------|:---|:----|
|root|d|object|obejct{1}|
|{1}|\__count|string|Get number of results in $inlinecount query|
|{1}|results|array|Array object {2}|
|{2}|Name|string|Account Name|
|{2}|\__published|Date|Creation date (UNIX time)|
|{2}|_Domain.Name|string|Domain名(null)|
|{2}|\__updated|Date|Update date (UNIX time)|
|{2}|\__metadata|object|Object{3}|
|{3}|etag|string|Etag Value|
|{3}|uri|string|URI of the resource created|
|{3}|type|string|UnitCtl.Account|

######Example
```Javascript
{
  "d": {
    "results": {
      "Name": "user",
      "LastAuthenticated": null,
      "__published": "/Date(1349355810698)/",
      "Cell": null,
      "__updated": "/Date(1349355810698)/",
      "Type": "basic",
      "__metadata": {
        "etag": "1-1349355810698",
        "type": "CellCtl.Account",
        "uri": "https://fqdn/cellname/__ctl/Account('user')"
      }
    }
  }
}
```



##<a name="retrieve">Retrieve Account

###Overview


Retrieve information of Account.

######Notes

* Content-Type header is treated as application/json. Request body is accepted only in json format.
* Content-Type header of the response is always application/json. The response body appears in json format.
* If you specify an atom as a $format query option, correctness of the response is not confirmed.

###Requirements

##### Privilege

auth-read

###Request

#####Request URL

```URL
/{Cell_name}/__ctl/Account('user')
```
or
```URL
/{Cell_name}/__ctl/Account(Name='user')
```


#####Method
GET

#####Request Query

|Query Name|Description|Value|Required|Notes|
|:------|:---|:-----|:----|:---|
|dc_cookie_peer|Authenticate with cookie|Value of 'dc_cookie_peer' returned from Authentication API|No|Invalid when specified Authentication header|

* [$select query](https://github.com/personium/io/wiki/OData-Common-Query#select)
* [$expand query](https://github.com/personium/io/wiki/OData-Common-Query#expand)
* [$format query](https://github.com/personium/io/wiki/OData-Common-Query#format)


#####Request Header

|Header Name|Description|Value|Required|Notes|
|:------|:---|:-----|:----|:---|
|X-HTTP-Method-Override|Overrides method|Any|No|If this value is specified at the time of the request in the POST method, the specified value is used as a method|
|X-Override|Overrides Header|${Name of the header to override}:${value}|No|Overrides the value of the HTTP header.If you want to override multiple headers, specify multiple X-Override.|
|X-Dc-RequestKey|Value of RequestKey field to be output to the event log|Alphanumeric characters: up to 128, _ (underscore), and - (hyphen)|No|If not specified then set 'PCS-${UNIX Time}'|
|Accept|Specifies the format of the response body|application/json|No|Default is [application/json]|
|Authorization|Specified when use Token Authentication <br>or Basic Authentication|Bearer {Token Value}<br>Basic {Basic Credential}|No|{Token Value} is obtained from Authentication API <br>{Basic Credential} is specified with Account name and password encoded in BASE64 |


#####Request Body

None

####CURL Example
```shell
curl "https://fqdn/cellname/__ctl/Account('user')" -X GET -v -k \
-H 'Authorization:Bearer auth_token'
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
|Location|URL of created resource||
|DataServiceVersion|OData Version||
|ETag|Version of resource||
|Access-Control-Allow-Origin|Header to allow CORS|Value is "*"|
|X-Dc-Version|API version||

#####Response Body

######Format
JSON

In response we get JSON Object, the JSON object is a defined object (sub-objects), the corresponding value of the type and Name (key) is as follows:

|Object|Name(key)|Type|Value|
|:-----|:--------|:---|:----|
|root|d|object|obejct{1}|
|{1}|\__count|string|Get number of results in $inlinecount query|
|{1}|results|array|Array object {2}|
|{2}|Name|String|Account Name|
|{2}|\__published|Date|Creation date (UNIX time)|
|{2}|Cell|String|null|
|{2}|LastAuthenticated|Date|The time last logged in|
|{2}|\__updated|Date|Update date (UNIX time)|
|{2}|Type|String|basic|
|{2}|\__metadata|object|Object{3}|
|{3}|etag|string|Etag Value|
|{3}|type|string|CellCtl.Account|
|{3}|uri|string|URI of the resource created|


######Example
```Javascript
{
  "d": {
    "results": {
      "Name": "user",
      "LastAuthenticated": null,
      "__published": "/Date(1349355810698)/",
      "Cell": null,
      "__updated": "/Date(1349355810698)/",
      "Type": "basic",
      "__metadata": {
        "etag": "1-1349355810698",
        "type": "CellCtl.Account",
        "uri": "https://fqdn/cellname/__ctl/Account('user')"
      }
    }
  }
}
```

##<a name="search">Search Account

###Overview


Search Accounts.

######Notes

* Content-Type header is treated as application/json. Request body is accepted only in json format.
* Content-Type header of the response is always application/json. The response body appears in json format.
* If you specify an atom as a $format query option, correctness of the response is not confirmed.

###Requirements

##### Privilege

auth-read

###Request

#####Request URL

```URL
/{Cell_name}/__ctl/Account
```

#####Method
GET

#####Request Query

|Query Name|Description|Value|Required|Notes|
|:------|:---|:-----|:----|:---|
|dc_cookie_peer|Authenticate with cookie|Value of 'dc_cookie_peer' returned from Authentication API|No|Invalid when specified Authentication header|

* [$select query](https://github.com/personium/io/wiki/OData-Common-Query#select)
* [$expand query](https://github.com/personium/io/wiki/OData-Common-Query#expand)
* [$format query](https://github.com/personium/io/wiki/OData-Common-Query#format)

follows are avialable when result is a list.

* [$filter query](https://github.com/personium/io/wiki/OData-Common-Query#filter)
* [$inlinecount query](https://github.com/personium/io/wiki/OData-Common-Query#inlinecount)
* [$orderby query](https://github.com/personium/io/wiki/OData-Common-Query#orderby)
* [$top query](https://github.com/personium/io/wiki/OData-Common-Query#top)
* [$skip query](https://github.com/personium/io/wiki/OData-Common-Query#skip)
* [full text search query](https://github.com/personium/io/wiki/OData-Common-Query#fulltextsearch)


#####Request Header

|Header Name|Description|Value|Required|Notes|
|:------|:---|:-----|:----|:---|
|X-HTTP-Method-Override|Overrides method|Any|No|If this value is specified at the time of the request in the POST method, the specified value is used as a method|
|X-Override|Overrides Header|${Name of the header to override}:${value}|No|Overrides the value of the HTTP header.If you want to override multiple headers, specify multiple X-Override.|
|X-Dc-RequestKey|Value of RequestKey field to be output to the event log|Alphanumeric characters: up to 128, _ (underscore), and - (hyphen)|No|If not specified then set 'PCS-${UNIX Time}'|
|Accept|Specifies the format of the response body|application/json|No|Default is [application/json]|
|Authorization|Specified when use Token Authentication <br>or Basic Authentication|Bearer {Token Value}<br>Basic {Basic Credential}|No|{Token Value} is obtained from Authentication API <br>{Basic Credential} is specified with Account name and password encoded in BASE64 |


#####Request Body

None

####CURL Example
```shell
curl 'https://fqdn/cellname/__ctl/Account' -X GET -v -k \
-H 'Authorization:Bearer auth_token'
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
|DataServiceVersion|OData Version||
|Access-Control-Allow-Origin|Header to allow CORS|Value is "*"|
|X-Dc-Version|API version|


#####Response Body

######Format
JSON

In response we get JSON Object, the JSON object is a defined object (sub-objects), the corresponding value of the type and Name (key) is as follows:

|Object|Name(key)|Type|Value|
|:-----|:--------|:---|:----|
|root|d|object|obejct{1}|
|{1}|\__count|string|Get number of results in $inlinecount query|
|{1}|results|array|Array object {2}|
|{2}|Name|String|Account Name|
|{2}|\__published|Date|Creation date (UNIX time)|
|{2}|Cell|String|null|
|{2}|LastAuthenticated|Date|The time last logged in|
|{2}|\__updated|Date|Update date (UNIX time)|
|{2}|Type|String|basic|
|{2}|\__metadata|object|Object{3}|
|{3}|etag|string|Etag Value|
|{3}|type|string|CellCtl.Account|
|{3}|uri|string|URI of the resource created|


######Example
```Javascript
{
  "d": {
    "results": [
      {
        "Name": "user",
        "__published": "/Date(1349355810698)/",
        "Cell": null,
        "LastAuthenticated":"/Date(1349355810699)/",
        "__updated": "/Date(1349355810698)/",
        "Type": "basic",
        "__metadata": {
          "etag": "1-1349355810698",
          "type": "CellCtl.Account",
          "uri": "https://fqdn/cellname/__ctl/Account('user')"
        }
      },
      {
        "Name": "user",
        "__published": "/Date(1349355810698)/",
        "Cell": null,
        "LastAuthenticated":null,
        "__updated": "/Date(1349355810698)/",
        "Type": "basic",
        "__metadata": {
          "etag": "1-1349355810698",
          "type": "CellCtl.Account",
          "uri": "https://fqdn/cellname/__ctl/Account('user2')"
        }
      },
    ]
  }
}

```



##<a name="update">Update  Account

###Overview

Update an Account or change password used in Authentication API.

######Notes

* Content-Type header is treated as application/json. Request body is accepted only in json format.
* Content-Type header of the response is always application/json. The response body appears in json format.
* If you specify an atom as a $format query option, correctness of the response is not confirmed.
* If-None-Match header will be ignored.

###Requirements

##### Privilege

auth

###Request

#####Request URL
```URL
/{Cell_name}/__ctl/Account(Name='user')
```
or
```URL
/{Cell_name}/__ctl/Account('user')
```

#####Method
PUT

#####Request Query

|Query Name|Description|Value|Required|Notes|
|:------|:---|:-----|:----|:---|
|dc_cookie_peer|Authenticate with cookie|Value of 'dc_cookie_peer' returned from Authentication API|No|Invalid when specified Authentication header|


#####Request Header

|Header Name|Description|Value|Required|Notes|
|:------|:---|:-----|:----|:---|
|X-HTTP-Method-Override|Overrides method|Any|No|If this value is specified at the time of the request in the POST method, the specified value is used as a method|
|X-Override|Overrides Header|${Name of the header to override}:${value}|No|Overrides the value of the HTTP header.If you want to override multiple headers, specify multiple X-Override.|
|X-Dc-RequestKey|Value of RequestKey field to be output to the event log|Alphanumeric characters: up to 128, _ (underscore), and - (hyphen)|No|If not specified then set 'PCS-${UNIX Time}'|
|Content-Type|Specifies the format of the request body|application/json|No|Default is [application/json]|
|Authorization|Specified when use Token Authentication <br>or Basic Authentication|Bearer {Token Value}<br>Basic {Basic Credential}|No|{Token Value} is obtained from Authentication API <br>{Basic Credential} is specified with Account name and password encoded in BASE64 |
|Accept|Specifies the format of the response body|application/json|No|Default is [application/json]|
|If-Match|Specifies Etag|ETag Value|No|Default is [*]|
|X-Dc-Credential|Specified to change the password used in Authentication API|String|No|Number of characters: 6-32<br>Character type: alphanumeric characters, - (hyphen) and _ (underscore)|

#####Request Body

######Format
JSON


|Property Name|Description|Value|Required|Notes|
|:------------|:----------|:-------|:----|:----|
|Name|Account Name|Number of digits: 1-128<br>Character types: a single-byte alphanumeric characters, \-(hyphen characters),\_(underscore characters)<br>First character must not be "\_" or ":|No||


#####Example
```JSON
{
  "Name": "hanako"
}

```
#####CURL Example
```shell
curl "https://fqdn/cellname/__ctl/Account('user')" -X PUT -v \
-H 'Authorization:Bearer auth_token' \
-H "If-Match: *" \
-H "X-Dc-Credential:password" \
-d '{"Name":"user"}' -k
```



###Response

#####Status Code
204

In case of error, please check following page.

[Error](https://github.com/personium/io/wiki/Error)


#####Response Header

|Header Name|Description|Notes|
|:----------|:----------|:----|
|ETag|Version of resource||
|DataServiceVersion|OData Version||
|Access-Control-Allow-Origin|Header to allow CORS|Value is "*"|
|X-Dc-Version|API version||


#####Response Body

None

##<a name="delete">Delete  Account

###Overview

Delete an Account.

######Notes

* Content-Type header is treated as application/json. Request body is accepted only in json format.
* Content-Type header of the response is always application/json. The response body appears in json format.
* If you specify an atom as a $format query option, correctness of the response is not confirmed.

###Requirements

##### Privilege

auth

###Request

#####Request URL
```URL
/{Cell_name}/__ctl/Account('user')
```
or
```URL
/{Cell_name}/__ctl/Account(Name='user')
```


#####Method
DELETE

#####Request Query

|Query Name|Description|Value|Required|Notes|
|:------|:---|:-----|:----|:---|
|dc_cookie_peer|Authenticate with cookie|Value of 'dc_cookie_peer' returned from Authentication API|No|Invalid when specified Authentication header|

#####Request Header

|Header Name|Description|Value|Required|Notes|
|:------|:---|:-----|:----|:---|
|X-HTTP-Method-Override|Overrides method|Any|No|If this value is specified at the time of the request in the POST method, the specified value is used as a method|
|X-Override|Overrides Header|${Name of the header to override}:${value}|No|Overrides the value of the HTTP header.If you want to override multiple headers, specify multiple X-Override.|
|X-Dc-RequestKey|Value of RequestKey field to be output to the event log|Alphanumeric characters: up to 128, _ (underscore), and - (hyphen)|No|If not specified then set 'PCS-${UNIX Time}'|
|Authorization|Specified when use Token Authentication <br>or Basic Authentication|Bearer {Token Value}<br>Basic {Basic Credential}|No|{Token Value} is obtained from Authentication API <br>{Basic Credential} is specified with Account name and password encoded in BASE64 |
|If-Match|Specifies Etag|ETag Value|No|Default is [*]|

#####Request Body

None

#####CURL Example
```shell
curl "https://fqdn/cellname/__ctl/Account('user')" -X DELETE -v -k \
-H 'Authorization:Bearer auth_token'
```

###Response

#####Status Code
204

In case of error, please check following page.

[Error](https://github.com/personium/io/wiki/Error)


#####Response Header

|Header Name|Description|Notes|
|:----------|:----------|:----|
|DataServiceVersion|OData Version||
|Access-Control-Allow-Origin|Header to allow CORS|Value is "*"|
|X-Dc-Version|API version||


#####Response Body

None


##<a name="changepw">Change Password

###Overview

Change the password of an Account.

######Notes

* We normally use [Update Account](#update) API to change password, but this API is used for management of system

###Requirements

##### Privilege

auth (Cell level)

###Request

#####Request URL
```URL
{Cell_name}/__mypassword
```

#####Method
PUT

#####Request Query

None

#####Request Header

|Header Name|Description|Value|Required|Notes|
|:------|:---|:-----|:----|:---|
|Authorization|Specified when use Token Authentication <br>or Basic Authentication|Bearer {Token Value}<br>Basic {Basic Credential}|Yes|{Token Value} is obtained from Authentication API <br>{Basic Credential} is specified with Account name and password encoded in BASE64 |
|X-Dc-Credential|Specified to change the password used in Authentication API|String|Yes|Number of characters: 6-32<br>Character type: alphanumeric characters, - (hyphen) and _ (underscore)|

#####Request Body

None

#####CURL Example
```shell
curl 'https://fqdn/cellname/__mypassword' -X PUT -v -k \
-H 'Authorization: Bearer auth_token' \
-H 'X-Dc-Credential: new_password' \
```

###Response

#####Status Code
204

In case of error, please check following page.

[Error](https://github.com/personium/io/wiki/Error)


#####Response Header

|Header Name|Description|Notes|
|:----------|:----------|:----|
|ETag|Version of resource||
|DataServiceVersion|OData Version||
|Access-Control-Allow-Origin|Header to allow CORS|Value is "*"|
|X-Dc-Version|API version||


#####Response Body

None

##<a name="privilegepromotion">Account Privilege Promotion

###Overview

Promote the privileges of Accounts as Unit User.

######Notes

###Requirements

##### Privilege

Master Token or Unit User Token is required to use this API.

###Request

#####Request URL
```URL
/{Cell_name}
```

#####Method
PROPPATCH

#####Request Query

None

#####Request Header

|Header Name|Description|Value|Required|Notes|
|:------|:---|:-----|:----|:---|
|X-HTTP-Method-Override|Overrides method|Any|No|If this value is specified at the time of the request in the POST method, the specified value is used as a method|
|X-Override|Overrides Header|${Name of the header to override}:${value}|No|Overrides the value of the HTTP header.If you want to override multiple headers, specify multiple X-Override.|
|X-Dc-RequestKey|Value of RequestKey field to be output to the event log|Alphanumeric characters: up to 128, _ (underscore), and - (hyphen)|No|If not specified then set 'PCS-${UNIX Time}'|
|Content-Type|Specifies the format of the request body|application/json|No|Default is [application/json]|
|Authorization|Specified when use Token Authentication <br>or Basic Authentication|Bearer {Token Value}<br>Basic {Basic Credential}|No|{Token Value} is obtained from Authentication API <br>{Basic Credential} is specified with Account name and password encoded in BASE64 |
|Accept|Specifies the format of the response body|application/json|No|Default is [application/json]|


#####Request Body

######Format
XML

######Namespace
|URI|Description|Prefix|
|:------------|:----------|:-------|
|DAV:|Namespace of WebDAV|D:|
|urn:x-dc1:xmlns|Namespace of personium.io|dc:|
|http&#58;//www.w3.com/standards/z39.50/|Namespace of Proppatch|Z:|

######Structure of XML
|Node Name|Namespace|Node Type|Description|Child elements|Notes|
|:------|:---|:-----|:----|:---|:-----|
|propertyupdate|D:|Elements|root of propertyupdate|set, remove||
|set|D:|Elements|Property settings|prop(multiple)||
|remove|D:|Elements|Property settings of removal|prop(multiple)||
|prop|D:|Elements|Property values|Any(1 or multiple)|When the parent is 'set', the nodes of child elements are treated as keys<br><br>When the parent is 'remove', the nodes of child elements are treated as keys which are removed|
|ownerRepresentativeAccounts|dc:|Elements|The list of Accounts to promote privilege|account(1 or multiple)||
|account|dc:|Elements|Promoted Account name|||

######DTD

```XML
<!ELEMENT propertyupdate (set, remove)>
<!ELEMENT set (prop*) >
<!ELEMENT remove (prop*) >
<!ELEMENT prop ANY>
<!ELEMENT ownerRepresentativeAccounts (account*)>
<!ELEMENT account (#PCDATA)>
```

#####Example
```XML
<D:propertyupdate xmlns:D="DAV:" xmlns:dc="urn:x-dc1:xmlns">
  <D:set>
    <D:prop>
      <dc:ownerRepresentativeAccounts>
       <dc:account>account1</dc:account>
       <dc:account>account2</dc:account>
      </dc:ownerRepresentativeAccounts>
    </D:prop>
  </D:set>
</D:propertyupdate>

```
#####CURL Example
```shell
curl https://fqdn/cell -X PROPPATCH -v -k \
-H "Authorization: Bearer auth-token" \
-d '<?xml version="1.0" encoding="utf-8" ?>
<D:propertyupdate xmlns:D="DAV:" xmlns:dc="urn:x-dc1:xmlns" xmlns:Z="http://www.w3.com/standards/z39.50/"><D:set><D:prop><dc:requireSchemaAuthz>confidential</dc:requireSchemaAuthz></D:prop></D:set></D:propertyupdate>'
```



###Response

#####Status Code
207

In case of error, please check following page.

[Error](https://github.com/personium/io/wiki/Error)


#####Response Header

|Header Name|Description|Notes|
|:----------|:----------|:----|
|ETag|Version of resource||
|DataServiceVersion|OData Version||
|Access-Control-Allow-Origin|Header to allow CORS|Value is "*"|
|X-Dc-Version|API version||


#####Response Body

######Format
XML

######Namespace
|URI|Description|Prefix|
|:------------|:----------|:-------|
|DAV:|Namespace of WebDAV|D:|

######Structure of XML
|Node Name|Namespace|Node Type|Description|Child elements|Notes|
|:------|:---|:-----|:----|:---|:-----|
|multistatus|D:|Elements|root of multistatus|response(1 or multiple)||
|response|D:|Elements|Contents of multistatus|href, propstat||
|href|D:|Elements|Resourse URL where PROPPATCH is executed |||
|propstat|D:|Elements|Results of property settings|prop, status||
|prop|D:|Elements|Contents of property settings||Describe as follows:<br>When 'set', keys and values <br><br>When 'remove', keys which are removed|
|status|D:|Elements|Status code of property settings||Return 200 in case of success|

######DTD

```XML
<!ELEMENT multistatus (response*)>
<!ELEMENT response (href, propstat)>
<!ELEMENT href (#PCDATA)>
<!ELEMENT propstat (prop, status)>
<!ELEMENT prop ANY>
<!ELEMENT status (#PCDATA)>
```

#####Example
```XML
<multistatus xmlns="DAV:">
    <response>
        <href>http://fqdn/cell/box/col</href>
        <propstat>
            <prop>
                <Z:Author xmlns:dc="urn:x-dc1:xmlns" xmlns:D="DAV:" xmlns:Z="http://www.w3.com/standards/z39.50/">Author1 update</Z:Author>
                <dc:hoge xmlns:D="DAV:" xmlns:dc="urn:x-dc1:xmlns" xmlns:Z="http://www.w3.com/standards/z39.50/">fuga</dc:hoge>
                <Z:Author xmlns:dc="urn:x-dc1:xmlns" xmlns:D="DAV:" xmlns:Z="http://www.w3.com/standards/z39.50/"/>
                <dc:hoge xmlns:D="DAV:" xmlns:dc="urn:x-dc1:xmlns" xmlns:Z="http://www.w3.com/standards/z39.50/"/>
            </prop>
            <status>HTTP/1.1 200 OK</status>
        </propstat>
    </response>
</multistatus>
```
