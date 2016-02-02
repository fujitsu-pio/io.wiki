* [Create Collection](#create)
* [Move Collection](#move)
* [Set Collection Properties](#setproperties)
* [Retrieve Collection Properties](#retrieveproperties)
* [Delete Collection](#delete)


##<a name="create">Create Collection


##<a name="move">Move Collection

###Overview

Move/rename WebDAV Collections/including files.
(Cannot change any properties of a collecion or files resource by Move method).

######Notes

* Content-Type header is treated as application/json. Request body is accepted only in json format.
* Content-Type header of the response is always application/json. The response body appears in json format.
* If you specify an atom as a $format query option, correctness of the response is not confirmed.

###Requirements

write  (both collections **moved from** and **moved toward**)

###Request

#####Request URL
```URL
/{Cell_name}/{Box_name}/{Collection_name}/
```

or

```URL
/{Cell_name}/{Box_name}/{Collection_name}/{File_name}
```

#####Method
MOVE


#####Request Header

|Header Name|Description|Value|Required|Notes|
|:------|:---|:-----|:----|:---|
|Destination|Destination Header|Absolute URI|Yes|Specifies a WebDAV collection (directory) name or a file name moved/renamed toward.|
|Overwrite|Overwite Header|"T" or "F"|No|If destination URI already exists, specifies to overwrite("T") or not overwrite("F"). <br>Default is "F". (This specification is not complied with RFC)|
|Depth|Move depth|"infinity"|No|Specifies the depth of moving elements in case a collection moved. Default is "infinity"|
|Authorization|Specified when use Token Authentication <br>or Basic Authentication|Bearer {Token Value}<br>Basic {Basic Credential}|No|{Token Value} is obtained from Authentication API <br>{Basic Credential} is specified with Account name and password encoded in BASE64 |

#####Request Body

none 

#####CURL Example

###### Rename collection (end slash is required)
   ```curl
   curl -X MOVE "http://[FQDN]/[cell]/[box]/[collection]/[old_name]/" 
   -H "Destination:http://[FQDN]/[cell]/[box]/[collection]/[new_name]/" -i -k -s
   ```

###### Rename file 
   ```curl
   curl -X MOVE "http://[FQDN]/[cell]/[box]/[collection]/[dir]/old.txt"
   -H "Destination:http://[FQDN]/[cell]/[box]/[collection]/[dir]/new.txt" -i -k -s
   ```

###### Move file 
   ```curl
   curl -X MOVE "http://[FQDN]/[cell]/[box]/[collection]/[from]/file.txt"
   -H "Destination:http://[FQDN]/[cell]/[box]/[collection]/[to]/file.txt" -i -k -s
   ```

###Response

#####Status Code

|Code|Message|Description|Notes|
|:---|:------|:----------|:----|
|201 |Created|Succeeded to move, the new resource was made.||
|204 |No Content|Succeeded to move, resource was overwrited.||
|400 |Bud Request|Some requset header values are invalid. |In case of a different server name is specified in `Destination` header from executing server.|
|409 |Conflict|There is no collection/Cell specified in `Destination` header value.||
|412 |Precondition Failed|Destination URI resource is already exist, but overwrite was forbidden (`Overwrite` header value is "F").||

In case of the other errors, please check following page.

[Error](https://github.com/personium/io/wiki/Error)


#####Response Header

|Header Name|Description|Notes|
|:----------|:----------|:----|
|Content-Type|Data type||
|Location|Created collction resource URL|Only when succeeded.|
|ETag|Resource version tag.|Only when succeeded.|
|DataServiceVersion|OData Version||
|Access-Control-Allow-Origin|Header to allow CORS|Value is "*"|
|X-Dc-Version|API version||

#####Response Body
* When succeeded, no response returned,

* In case of Multi-status responce (207), when errors occur in proccessing, response body samples is below:

```
HTTP/1.1 207 Multi-Status 
  Content-Type: application/xml; charset="utf-8" 
  Content-Length: xxxx 

  <?xml version="1.0" encoding="utf-8" ?> 
  <d:multistatus xmlns:d='DAV:'> 
    <d:response> 
      <d:href>http://www.example.com/othercontainer/C2/</d:href> 
      <d:status>HTTP/1.1 500 Server error</d:status>
    </d:response> 
  </d:multistatus> 
```
* The other cases of error  error messages are returned.


##<a name="setproperties">Set Collection Properties


##<a name="retrieveproperties">Retrieve Collection Properties


##<a name="delete">Delete Collection




