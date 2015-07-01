Unless you are planning to annotate the content you publish through the same server, it is necessary to set up a proxy so that the [Same origin policy](http://en.wikipedia.org/wiki/Same_origin_policy) is not violated.

## Apache web server
We normally use the Apache HTTP server as proxy. In order to set up the server properly, the following steps have to be performed.

 1. Downloading and installing Apache HTTP server
 2. Configure the server proxy features

**Note**: the Proxy is necessary for Domeo to fully function. However, the Proxy does not play any role when you are running the DomeoClient in hosted mode, or when you are testing other features of the Domeo platform that are not related to annotation.

## Setup

Depending on the version of Apache HTTP server you are using, the following instructions might change.

Edit the file
    /etc/apache2/httpd.conf

Finding the file
     
    ps -ef | grep apache
    Will give something like
     0 59502     1   0   0:02.52 ??         0:03.34 /usr/local/apache2/bin/httpd -k start
    70 59503 59502   0   0:00.00 ??         0:00.00 /usr/local/apache2/bin/httpd -k start
    70 59506 59502   0   0:00.04 ??         0:00.10 /usr/local/apache2/bin/httpd -k start
    ...

    $ /usr/local/apache2/bin/httpd -V

Adding the following:
 
    Listen 3333
 
    #Enable mod_rewrite module
    RewriteEngine on
    SSLProxyEngine On
 
    RewriteRule ^/(Domeo($|(\/.*)$)) http://IP_SERVER:8080/$1 [P]
    #This entry deals with application web redirects.
    ProxyPassReverse /Domeo http://<IP_SERVER>:8080/Domeo

    #Load function to unescape strings and name it unencode
    RewriteMap unencode int:unescape

    #If the url pattern start with /proxy/htt etc, take whatever is after /proxy, url encode it and go there.
    #The P flag is the Proxy flag
    #Note that this scheme assumes that the target URL is URL encode twice.
    #For some peculiar reason, the proxy will work with the url-encoded url. Don't know the reason but here it is.
    RewriteRule ^/proxy/(htt.*)$ ${unencode:$1} [P]

    #In the case where an document uses a relative path to a resource like a CSS style sheet or 
    #Javascript and the path DOES NOT start with a slash (/),
    #rewrite the requested url based the http-referrer header in the request (which should be the 
    #original document url) and append the relative URL resource path
    #The browser, will be redirected to the new URL
    #The REGEX extracts the scheme, server address,port, and the directory path from the REFERER url
    #Some notes for future reference (the variables with $ in the rewrite rule are regex groups from 
    #the first RewriteRule expression)
    #The variables with the % in the RewriteRule are from the regex groups in the RewriteCond expression
    RewriteCond ${unencode:${unencode:%{HTTP_REFERER}}} ^https?:\/\/.*\/proxy/(http:\/\/(([a-zA-Z0-9-]+\.?)*[a-zA-Z0-9-]+\.?)(:\d+)?)($|\/(\(([^\\/]+\/)*))([^\/]*)*)$
    RewriteRule ^/proxy/(.*)$ %1/%6$1 [L]

    #In the case where html document refers to a resource using a relative path with a leading slash (/)
    #First check that the referrer header matches one of our proxy URLs (otherwise leave it alone)
    #Then from the referrer url, take the portion of the proxied URL that contains the protocol,server, 
    #and port number.
    #and append the resource relative path
    #Parse out the URL minus any parameters
    RewriteCond ${unencode:${unencode:%{HTTP_REFERER}}} ^https?:\/\/.*\/proxy/(http:\/\/(([a-zA-Z0-9-]+\.?)*[a-zA-Z0-9-]+\.?)(:\d+)?).*?$
    RewriteRule ^/(.*) %1/$1 [L]

Then you need to enable the following modules (or make sure they are enabled):

    sudo a2enmod proxy
    sudo a2enmod proxy_http
    sudo a2enmod rewrite

In some Apache Server versions that might look like:

    LoadModule rewrite_module modules/mod_rewrite.so
    LoadModule proxy_module modules/mod_proxy.so
    LoadModule proxy_http_module modules/mod_proxy_http.so

Finally it is necessary to restart the server:  

    sudo /etc/init.d/apache2 restart