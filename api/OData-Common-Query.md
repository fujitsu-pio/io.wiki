Following OData queries are available.


* [$select query](#select)
* [$expand query](#expand)
* [$format query](#format)

Follows are avialable when retireving list.

* [$filter query](#filter)
* [$inlinecount query](#inlinecount)
* [$orderby query](#orderby)
* [$top query](#top)
* [$skip query](#skip)
* [full text search query](#fulltextsearch)


##<a name="$select">$select query

### Overview

Specify the properties of entity to be returned. If omitted, all aquired properties are returned. Following properties are always returned.

 \__id
* \__published
* \__updated
* \__metadata

######Notes
* Non-existing property name will be ignored.
* If value of specified Dynamic properties are NULL, properties and values are not returned.
* Property name is specified without enclosed in single quote.

### Query
**$select={propetyName}**

|Path|Description|
|:---|:----------|
|{propetyName}|Name of Returned Property<br>Use comma-delimination to specify multiple properties.|

#####Example
Specifies Name and Category

```shell
$select=Name,Category
```

Specifies all properties

```shell
$select=*
```
##<a name="$expand">$expand query

### Overview

Retrieve related entites by given NavigatioProperty.

This query have following limits.
* Maximum Number of related Items(list): 100
* Maximum Number of related Items(Single entity): 1000
* Maximum Number of NavigationPropertyName to specify(list): 2
* Maximum Number of NavigationPropertyName to specify(Single entity): 10


Sort order are following

|Releation|Sort Condition|Order|
|:--------|:--------|:----|
|0..1 : 0..1|Entity creation date of the navigation property to expand|Descending|
|0..1 : \*|Entity creation date of the navigation property to expand|Descending|
|\* : 0..1|Entity creation date of the navigation property to expand|Descending|
|\* : \*|Link information creation date with the navigation property to expand|Descending|


### Query
**$expand=_{NavigationPropertyName}**

|Path|Description|
|:---|:----------|
|{NavigationPropertyName}|NavigationPropertyName to be expand|

If Non-existing NavagationPropertyName is specified, "400 Bad request" will be returned.

#####Example
Retrieve Animal from Keeper.

```shell
$expand=_Animal
```

##<a name="$select">$format query
##<a name="$filter">$filter query
##<a name="$inlinecount">$inlinecount query
##<a name="$inlinecount">$orderby query
##<a name="$top">$top query
##<a name="$skip">$skip query
##<a name="$fulltextsearch">full text search query
