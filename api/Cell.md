#Cell

##Create  Cell

###Overview


Create a new cell.

######Notes

* Content-Type header is treated as application/json. Request body is accepted only in json format.
* Content-Type header of the response is always application/json. The response body appears in json format.
* If you specify an atom as a $format query option, correctness of the response is not confirmed.

###Requirements

Master Token or Unit User Token is required to use this API.

###Request

#####Request URL
```URL
/__ctl/Cell
```

#####Method 
POST

#####Request Query

No Request Query

#####Request Header

|Header Name|Description|Value|Required|Notes|
|:------|:---|:-----|:----|:---|
|X-HTTP-Method-Override|Overrides method|Any|No|If this value is specified at the time of the request in the POST method, the specified value is used as a method|
|X-Override|Overrides Header|${Name of the header to override}:${value}|No|Overrides the value of the HTTP header.If you want to override multiple headers, specify multiple X-Override.|
|X-Dc-RequestKey|Value of RequestKey field to be output to the event log|Alphanumeric characters: up to 128, _ (underscore), and - (hyphen)|No|{Name of the header to override} $: $ {value}|
|Content-Type|Specifies the format of the request body|application/json|No|Default is [application/json]|
|Accept|Specifies the format of the response body|application/json|No|Default is [application/json]|

#####Request Body

######Format
JSON


|Property Name|Description|Value|Required|Notes|
|:------------|:----------|:-------|:----|
|Name|Cell Name|Number of digits: 1-128<br>Character types: a single-byte alphanumeric characters, - (hyphen characters),\_(underscore characters)<br>First character must not be \_ or :|No||


######Example
```JSON
{"Name":"cellname"}
```
###Response

#####Status Code
201

#####Response Header

|Header Name|Description|Notes|
|:----------|:----------|:----|
|X-Dc-Version|API version||
|Access-Control-Allow-Origin|Header to allow CORS|Value is "*"|
|Content-Type|Content type of response||
|Location|URL of created resource||
|ETag|Version of resource||
|DataServiceVersion|OData Version||


#####Response Body

######Format
JSON

In response we get JSON Object, the JSON object is a defined object (sub-objects), the corresponding value of the type and Name (key) is as follows:

|Object|Name(key)|Type|Value|
|:-----|:--------|:---|:----|
|root|d|object|obejct{1}|
|{1}|\__count|string|Get number of results in $inlinecount query|
|{1}|results|array|Array object {2}|
|{2}|Name|string|Cell Name|
|{2}|\__published|Date|Creation date (UNIX time)|
|{2}|_Domain.Name|string|Domain名(null)|
|{2}|\__updated|Date|Update date (UNIX time)|
|{2}|\__metadata|object|Object{3}|
|{3}|etag|string|Etag Value|
|{3}|uri|string|URI of the resource created|
|{3}|type|string|UnitCtl.Cell|

######Example
```Javascript
{
  "d":{
    "results":{
       "Name":"cellname",
       "__published":"\/Date(1347498017297)\/",
       "_Domain.Name":null,
       "__updated":"\/Date(1347498017297)\/",
       "__metadata":{
          "etag":"1-1347498017297",
          "type":"UnitCtl.Cell",
          "uri":"https://sample.jp.fujitsu.com/__ctl/Cell(Name='cellname',_Domain.Name=null)" 
         }
       }
    }
}
```

######Special Characters
Following character inclueded in response will be escaped.

|Name/Description|Control characters(Unicode)|escaped character|
|:---------------|:--------------------------|:----------------|
|BACKSPACE|U+0008|	\b|
|CHARACTER TABULATION|U+0009|\t|
|LINE FEED|U+000A|\n|
|FORM FEED|U+000C|\f|
|CARRIAGE RETURN|U+000D|\r|
|SOLIDUS|U+002F|\/|
|REVERSE SOLIDUS|U+005C|\\|
|Other| U+0000 - U+0007<br>U+000B<br>U+000E - U+0015<br>U+0017 - U+001F<br>U+007F|\u{character}<br><br>Example<br>\u0000|

####Error

#####Error Code
|Code|Message|Description|Notes|
|:---|:------|:----------|:----|
|400|Bad Request|Format of the request header is invalid<br>Format of the request body is invalid||
|401|Unauthorized|Authentication Token is invalid||
|403|Forbidden|Access privilege are insufficient||
|404|Not Found|Specifies the resource that does not exist||
|405|Method Not Allowed|Specifies that the request method is not allowed||
|409|The entity already exists.|If the name of the cell in "_Domain.Name" and "Name" are same||

#####Response Body
|object|Name(Key)|Type|Value|
|:-----|:--------|:---|:----|
|root|code|string|Error code|
|root|message|object|object{1}|
|{1}|lang|string|language<br>fixed:en|
|{1}|value|string|Error Message|


###CURL Example
```shell
curl 'https://fqdn/__ctl/Cell' -X POST -v -k \
-d '{"Name":"cellname"}' \
-H 'Authorization:Bearer auth_token'
```


##Retrieve  Cell

###Overview


Retrieve information of cell.

######Notes

* Content-Type header is treated as application/json. Request body is accepted only in json format.
* Content-Type header of the response is always application/json. The response body appears in json format.
* If you specify an atom as a $format query option, correctness of the response is not confirmed.

###Requirements

Master Token or Unit User Token is required to use this API.

###Request

#####Request URL

```URL
/_ctl/Cell('{name}')
```
or
```URL
/_ctl/Cell(Name='{name}')
```
or

```URL
/__ctl/Cell(Name='{name}', _Domain.Name='{DomainName}' )
```

If you omit the parameter _Domain.Name, personium.io process it as null is specified.

#####Method 
GET

#####Request Query

* [$select query]()
* [$expand query]()
* [$format query]()


#####Request Header

|Header Name|Description|Value|Required|Notes|
|:------|:---|:-----|:----|:---|
|X-HTTP-Method-Override|Overrides method|Any|No|If this value is specified at the time of the request in the POST method, the specified value is used as a method|
|X-Override|Overrides Header|${Name of the header to override}:${value}|No|Overrides the value of the HTTP header.If you want to override multiple headers, specify multiple X-Override.|
|X-Dc-RequestKey|Value of RequestKey field to be output to the event log|Alphanumeric characters: up to 128, _ (underscore), and - (hyphen)|No|{Name of the header to override} $: $ {value}|
|Accept|Specifies the format of the response body|application/json|No|Default is [application/json]|


#####Request Body

None

###Response

#####Status Code
200


#####Response Body

######Format
JSON

In response we get JSON Object, the JSON object is a defined object (sub-objects), the corresponding value of the type and Name (key) is as follows:

|Object|Name(key)|Type|Value|
|:-----|:--------|:---|:----|
|root|d|object|obejct{1}|
|{1}|\__count|string|Get number of results in $inlinecount query|
|{1}|results|array|Array object {2}|
|{2}|Name|string|Cell Name|
|{2}|\__published|Date|Creation date (UNIX time)|
|{2}|_Domain.Name|string|Domain名(null)|
|{2}|\__updated|Date|Update date (UNIX time)|
|{2}|\__metadata|object|Object{3}|
|{3}|etag|string|Etag Value|
|{3}|uri|string|URI of the resource created|
|{3}|type|string|UnitCtl.Cell|

######Example
```Javascript
{
  "d":{
    "results":{
       "Name":"cellname",
       "__published":"\/Date(1347498017297)\/",
       "_Domain.Name":null,
       "__updated":"\/Date(1347498017297)\/",
       "__metadata":{
          "etag":"1-1347498017297",
          "type":"UnitCtl.Cell",
          "uri":"https://sample.jp.fujitsu.com/__ctl/Cell(Name='cellname',_Domain.Name=null)" 
         }
       }
    }
}
```

######Special Characters
Following character inclueded in response will be escaped.

|Name/Description|Control characters(Unicode)|escaped character|
|:---------------|:--------------------------|:----------------|
|BACKSPACE|U+0008|	\b|
|CHARACTER TABULATION|U+0009|\t|
|LINE FEED|U+000A|\n|
|FORM FEED|U+000C|\f|
|CARRIAGE RETURN|U+000D|\r|
|SOLIDUS|U+002F|\/|
|REVERSE SOLIDUS|U+005C|\\|
|Other| U+0000 - U+0007<br>U+000B<br>U+000E - U+0015<br>U+0017 - U+001F<br>U+007F|\u{character}<br><br>Example<br>\u0000|

####Error

#####Error Code
|Code|Message|Description|Notes|
|:---|:------|:----------|:----|
|400|Bad Request|Format of the request header is invalid<br>Format of the request body is invalid||
|401|Unauthorized|Authentication Token is invalid||
|403|Forbidden|Access privilege are insufficient||
|404|Not Found|Specifies the resource that does not exist||
|405|Method Not Allowed|Specifies that the request method is not allowed||
|409|The entity already exists.|If the name of the cell in "_Domain.Name" and "Name" are same||

#####Response Body
|object|Name(Key)|Type|Value|
|:-----|:--------|:---|:----|
|root|code|string|Error code|
|ルート|message|object|object{1}|
|{1}|lang|string|language<br>fixed:en|
|{1}|value|string|Error Message|


###CURL Example
```shell
curl "https://fqdn/__ctl/Cell('Cell')" -X GET -v -k \
-H 'Authorization:Bearer auth_token'
```