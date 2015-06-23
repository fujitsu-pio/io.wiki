####Error Code

|Code|Message|Description|Notes|
|:---|:------|:----------|:----|
|400|Bad Request|Format of the request header is invalid<br>Format of the request body is invalid||
|401|Unauthorized|Authentication Token is invalid||
|403|Forbidden|Access privilege are insufficient||
|404|Not Found|Specifies the resource that does not exist||
|405|Method Not Allowed|Specifies that the request method is not allowed||
|409|The entity already exists.|If the name of the cell in "\_Domain.Name" and "Name" are same||

#####Response Body
|object|Name(Key)|Type|Value|
|:-----|:--------|:---|:----|
|root|code|string|Error code|
|ルート|message|object|object{1}|
|{1}|lang|string|language<br>fixed:en|
|{1}|value|string|Error Message|

