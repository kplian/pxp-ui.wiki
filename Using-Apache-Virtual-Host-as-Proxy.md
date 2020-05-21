In this wiki we'll see how to use Apache virtual host as proxy to redirect requests to desired port:

To create a regular virtual host for Apache we should follow these steps:

### * Configure your domain name

You should do this step in your domain server, the domain name will be used to configure your virtual host

### * Create your domain name file in /etc/httpd/sites-available/my-domain.conf

For example I'm creating a virtual host for domain example.kplian.com so I'll create file:  

`vim /etc/httpd/sites-available/example.kplian.conf`

You'll need to create _sites-available_ folder if needed

### * Check if http proxy is enabled:

Search in /etc/httpd/conf/httpd.conf or /etc/httpd/conf.modules.d/00-proxy.conf exists these uncommented lines:

```sh
LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_http_module modules/mod_proxy_http.so
```

### * Content of virtual host file

The new file you create will have this content:

```sh
<VirtualHost *:80>
 ServerName www.example.kplian.com 
 ServerAlias example.kplian.com 
 ProxyRequests On
 ProxyPass / http://localhost:3000/
 ProxyPassReverse / http://localhost:3000/
</VirtualHost>
```

A regular virtual host looks like this:

```sh
<VirtualHost *:80>
    ServerName www.example.kplian.com
    ServerAlias example.kplian.com
    DocumentRoot /var/www/html/example
    ErrorLog /var/www/html/example/error.log
    CustomLog /var/www/html/example/requests.log combined
</VirtualHost>
```

### * Create a link file in enable-sites folder (create folder if necessary)

`ln -s /etc/httpd/sites-available/pxp-ui.conf /etc/httpd/sites-enabled/pxp-ui.conf`

### * Import enabled sites from httpd.conf file

Add this line to httpd.conf file:

```sh
IncludeOptional sites-enabled/*.conf
```
### * Restart apache

`systemctl restart httpd`

### * Congratulations!!! you should be able to acces to your pxp-ui application through http://example.kplian.com
