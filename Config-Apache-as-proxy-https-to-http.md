Apache listne on port https://localhost:82 and redirect to http://localhost:81

1. Install apache    
`apt-get install apache2`    
2. enable the Apache SSL module    
`a2enmod ssl`    
3. activate the default website    
`a2ensite default-ssl`    
4. install proxy module    
`a2enmod proxy_http`    
5. configure https default site /etc/apache2/sites-enabled/default-ssl.conf    
`<IfModule mod_ssl.c>`    
        `<VirtualHost _default_:82>`    
                `ServerAdmin webmaster@localhost`    
`ProxyRequests Off`    
    `ProxyVia Off`    
    
    `<Proxy *>`    
         `Require all granted`    
    `</Proxy>`    
    `ProxyPass / http://localhost:81/`    
    `ProxyPassReverse / http://localhost:81/`    

6. edit ports on nano /etc/apache2/ports.conf    
    `<IfModule ssl_module>`    
        `Listen 82`    
`</IfModule>`       
`<IfModule mod_gnutls.c>`    
        `Listen 82`    
`</IfModule>`    


