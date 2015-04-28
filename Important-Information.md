Please read following information before using personium.io.



##HTTPS
You must use HTTPS to access personium.io in  for security.

##Master Token/Unit User Token
Master Token/Unit User Token is the token which have special privilage.
You can execute all api operation with it.(ACL settings will be ignored)
Thus,keep these token secret(Never embedd with client application)

Also, please change or disable Master Token before using personium.io.

##Status API

This endpoint is designed for administrative access from internal network.
(no authentication /access control)

Thus, using reverse proxy to filter accessing this api is strongly recommended.


Below are configuration example for nginx

```
        location ~ ^/__status/?$ {
            deny all;
}
```

##Domain and URL

###Transefer original request URL and uri scheme
In case using reverce proxy, please make sure that pass personium.io original host header and uri scheme.


Below are configuration example for nginx

```
            proxy_set_header Host $http_host;
            proxy_set_header X-Forwarded-Proto http;
```
###Keep domain name
Because of its distributed architecture, personium.io stores url information including domain name.
Please keep domain name after you start using personium.io.


###personium.io Unit URL

Please make sure that personium.io unit url is "https://{domainname}/".
(not "https:/{domainname}/{subdir}/")


When you need to deploy dc-core to sub-directory of the application server,
you need to rewrite URL using reverse proxy.



##dc1-engine Deployment

You can deploy dc1-engine on same server with dc1-core, or different server.
For either case, please make sure that

 - dc1-core can send http request to dc1-engine server
 - dc1-engine can resolve domainname and send http request to the endpoint of the personium.io with domain name.


##Authentic Data Store(ADS)
For production use, using ADS is strongly recomennded to keep your data safe.


