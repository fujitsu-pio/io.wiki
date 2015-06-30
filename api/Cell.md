* [Create Cell](#create)
* [Retrieve Cell](#retrieve)
* [Search Cell](#search)
* [Update Cell](#update)
* [Delete Cell](#delete)
* [Delete Cell (Recursive)](#deleterecursive)




##<a name="create">Create  Cell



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
|:------------|:----------|:-------|:----|:----|
|Name|Cell Name|Number of digits: 1-128<br>Character types: a single-byte alphanumeric characters, \-(hyphen characters),\_(underscore characters)<br>First character must not be "\_" or ":|Yes||


#####Example
```JSON
{"Name":"cellname"}
```
#####CURL Example
```shell
curl 'https://fqdn/__ctl/Cell' -X POST -v -k \
-d '{"Name":"cellname"}' \
-H 'Authorization:Bearer auth_token'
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



##<a name="retrieve">Retrieve Cell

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

If you omit the parameter \_Domain.Name, personium.io process it as null is specified.

#####Method
GET

#####Request Query

* [$select query](https://github.com/personium/io/wiki/OData-Common-Query#select)
* [$expand query](https://github.com/personium/io/wiki/OData-Common-Query#expand)
* [$format query](https://github.com/personium/io/wiki/OData-Common-Query#format)


#####Request Header

|Header Name|Description|Value|Required|Notes|
|:------|:---|:-----|:----|:---|
|X-HTTP-Method-Override|Overrides method|Any|No|If this value is specified at the time of the request in the POST method, the specified value is used as a method|
|X-Override|Overrides Header|${Name of the header to override}:${value}|No|Overrides the value of the HTTP header.If you want to override multiple headers, specify multiple X-Override.|
|X-Dc-RequestKey|Value of RequestKey field to be output to the event log|Alphanumeric characters: up to 128, _ (underscore), and - (hyphen)|No|{Name of the header to override} $: $ {value}|
|Accept|Specifies the format of the response body|application/json|No|Default is [application/json]|


#####Request Body

None

####CURL Example
```shell
curl "https://fqdn/__ctl/Cell('Cell')" -X GET -v -k \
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

##<a name="search">Search Cell

###Overview


Search cell.

######Notes

* Content-Type header is treated as application/json. Request body is accepted only in json format.
* Content-Type header of the response is always application/json. The response body appears in json format.
* If you specify an atom as a $format query option, correctness of the response is not confirmed.

###Requirements

Master Token or Unit User Token is required to use this API.

###Request

#####Request URL

```URL
/_ctl/Cell
```

#####Method
GET

#####Request Query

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
|X-Dc-RequestKey|Value of RequestKey field to be output to the event log|Alphanumeric characters: up to 128, _ (underscore), and - (hyphen)|No|{Name of the header to override} $: $ {value}|
|Accept|Specifies the format of the response body|application/json|No|Default is [application/json]|


#####Request Body

None

####CURL Example
```shell
curl 'https://fqdn/__ctl/Cell' -X GET -v -k \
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
  "d" : {
    "results": [{
      "__metadata": {
        "uri": "https://sample.jp.fujitsu.com/__ctl/Cell(Name='cellname',_Domain.Name='domain')",
        "etag" : "1-1335147339000",
        "type": "UnitCtl.Cell"
      },
      "Name"        : "cellname",
      "_Domain.Name": "domain",
      "__published" : "/Date(1335147338609)/",
      "__updated"   : "/Date(1335147339000)/"
      },
      {
      "__metadata": {
        "uri": "https://sample.jp.fujitsu.com/__ctl/Cell(Name='cellname01',_Domain.Name=null)",
        "etag" : "1-1335147350000",
        "type": "UnitCtl.Cell"
      },
      "Name"        : "cellname01",
      "_Domain.Name": "null",
      "__published" : "/Date(1335147349000)/",
      "__updated"   : "/Date(1335147350000)/"
      }]
   }
}

```



##<a name="update">Update  Cell

###Overview


Update a cell.

######Notes

* Content-Type header is treated as application/json. Request body is accepted only in json format.
* Content-Type header of the response is always application/json. The response body appears in json format.
* If you specify an atom as a $format query option, correctness of the response is not confirmed.
* If-None-Match header will be ignored.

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


#####Method
PUT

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
|If-Match|Specifies Etag|ETag Value|No|Default is [*]|

#####Request Body

######Format
JSON


|Property Name|Description|Value|Required|Notes|
|:------------|:----------|:-------|:----|:----|
|Name|Cell Name|Number of digits: 1-128<br>Character types: a single-byte alphanumeric characters, \-(hyphen characters),\_(underscore characters)<br>First character must not be "\_" or ":|No||


#####Example
```JSON
{"Name":"cellname"}
```
#####CURL Example
```shell
curl "https://fqdn/__ctl/Cell(Name='cellname')"  -X PUT -v -k \
-H "Authorization: Bearer auth_token" \
-d '{"Name":"cellname"}'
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

##<a name="delete">Delete  Cell

###Overview


Delete a cell.
If Box, Account, Role, External Cell, External Role, Relation exists in the cell,
409 error will be returned and delete operation will not be started.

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
If you omit the parameter \_Domain.Name, personium.io process it as null is specified.


#####Method
Delete

#####Request Query

No Request Query

#####Request Header

|Header Name|Description|Value|Required|Notes|
|:------|:---|:-----|:----|:---|
|X-HTTP-Method-Override|Overrides method|Any|No|If this value is specified at the time of the request in the POST method, the specified value is used as a method|
|X-Override|Overrides Header|${Name of the header to override}:${value}|No|Overrides the value of the HTTP header.If you want to override multiple headers, specify multiple X-Override.|
|X-Dc-RequestKey|Value of RequestKey field to be output to the event log|Alphanumeric characters: up to 128, _ (underscore), and - (hyphen)|No|{Name of the header to override} $: $ {value}|
|If-Match|Specifies Etag|ETag Value|No|Default is [*]|

#####Request Body

None

#####CURL Example
```shell
curl "https://fqdn/__ctl/Cell(Name='cellname',_Domain.Name=null)" -X DELETE -v \
-H "Authorization: Bearer auth_token" -k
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

##<a name="deleterecursive">Delete  Cell (Recursive)

###Overview

Delete a cell and following resources in the cell.

* Box
* Account
* Role
* Relation
* ExtCell
* ExtRole
* ReceivedMessage
* SentMessage
* Collection
* AssociationEnd
* EntityType
* ComplexType
* Property
* ComplexTypeProperty
* $links
* WebDAV Collection and all data
* OData Service Collection and all data
* Engine Service Collection and all data


###Requirements

Master Token or Unit User Token is required to use this API.

###Request

#####Request URL
```URL
/{CellName})
```


#####Method
Delete

#####Request Query

No Request Query

#####Request Header

|Header Name|Description|Value|Required|Notes|
|:------|:---|:-----|:----|:---|
|X-HTTP-Method-Override|Overrides method|Any|No|If this value is specified at the time of the request in the POST method, the specified value is used as a method|
|X-Override|Overrides Header|${Name of the header to override}:${value}|No|Overrides the value of the HTTP header.If you want to override multiple headers, specify multiple X-Override.|
|X-Dc-RequestKey|Value of RequestKey field to be output to the event log|Alphanumeric characters: up to 128, _ (underscore), and - (hyphen)|No|{Name of the header to override} $: $ {value}|
|X-Dc-Recursive|Enable recursieve relete|true<br>false|No|false or no header,return error 412|

#####Request Body

None

#####CURL Example
```shell
curl "https://fqdn/cellname" -X DELETE -v \
-H "If-Match: *" \
-H "Authorization: Bearer auth_token" -k \
-H "X-Dc-Recursive: true" -k
```



###Response

#####Status Code
204

In case of error, please check following page.

[Error](https://github.com/personium/io/wiki/Error)


#####Response Header

|Header Name|Description|Notes|
|:----------|:----------|:----|
|Access-Control-Allow-Origin|Header to allow CORS|Value is "*"|
|X-Dc-Version|API version||


#####Response Body

None
