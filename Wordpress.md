# Wordpress Installation

Wordpress was migrated from server, but wordpress installations can be found all over the web, for instance

https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-lemp-on-ubuntu-18-04

# Wordpress Config

## Nginx

Move to the folder where nginx contains all its access handling procedures for the websites and create a new file

```bash
cd /etc/nginx/sites-available
sudo nano wordpress
```

and paste the following content into it:


```nginx
server {
    listen       80;
    server_name  wordpress.enigma.home-webserver.de www.wordpress.enigma.home-webserver.de;


    # redirect only to ssl side if the host is correct, otherwise return error.
    if ($host = "wordpress.enigma.home-webserver.de"){
         rewrite ^ https://$server_name$request_uri? redirect;
    }

    if ($host = "www.wordpress.enigma.home-webserver.de"){
         rewrite ^ https://$server_name$request_uri? redirect;
    }

    return 403;

    #rewrite ^ https://$http_host$request_uri? permanent;    # force redirect http to https
    #rewrite ^(.*) https://$server_name permanent;
}
```

and for the ssl connection create a file `wordpress_ssl` with the content:

```nginx
server {

    listen 443 ssl;
    # path to your cacert.pem:
    ssl_certificate /etc/letsencrypt/live/wordpress.enigma.home-webserver.de/fullchain.pem; # managed b$
    # path to your privkey.pem
    ssl_certificate_key /etc/letsencrypt/live/wordpress.enigma.home-webserver.de/privkey.pem; # managed$

    server_name wordpress.enigma.home-webserver.de www.wordpress.enigma.home-webserver.de;

    access_log /var/log/nginx/wordpress-access.log;
    error_log /var/log/nginx/wordpress-error.log;

    # Although the certificate could be used for other subdomains, which will
    # be not certified anyway, the following check prevents any acceptance of
    # non-matching subdomains otherwise stated in the server name:

    set $check_flag 0; # set the check flag to true if match is successful

    if ($host = "wordpress.enigma.home-webserver.de"){
        set $check_flag 1;
    }

    if ($host = "www.wordpress.enigma.home-webserver.de"){
        set $check_flag 1;
    }

    if ($check_flag = 0){
        return 403;
    }

    root /var/www/html/wordpress;
    index index.php index.html index.htm;

    client_max_body_size 100M;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # Due to the fact that PHP is handled separately in Nginx,
    # we pass these files off to the php-fpm program. This is
    # implemented through a socket.

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php7.1-fpm.sock;
        fastcgi_param   SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        include fastcgi_params;
    }

    location /doc/ {
        alias /usr/share/doc/;
        autoindex on;
        allow 127.0.0.1;
        deny all;
    }

   # Nginx should deny access to any .htaccess or other
   # files that begin with .ht in our directory:
    location ~ /\.ht {
        deny all;
    }

}


```

By creating symbolic links in the folder `/etc/nginx/sites-enabled` to the actual configuration, you will activate the current site definition.

```bash
sudo ln -s /etc/nginx/sites-available/wordpress /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/wordpress_ssl /etc/nginx/sites-enabled/
```

Check, whether the nginx settings are valid by

```bash
sudo nginx -s reload
```

## Generate SSL certificate with lets encrypt

As a last step, we need to generate the certificate with certbot, by using

```bash
sudo certbot --nginx -d wordpress.enigma.home-webserver.de -d www.wordpress.enigma.home-webserver.de
```

You will be asked two things:

First if you want to redirect traffic to https. Choose [1] since we have already configured that.

Second, (if needed) type in the required webaddress (i.e. webmaster@enigma.home-webserver.de but remember, this email should exist!!) and agree to the terms.

Now seafile is activated for ssl usage. Test this by entering the URL in the following website:

https://www.ssllabs.com/ssltest/index.html .


## Permissions for Wordpress folder

It has to be made sure that the `www-data` user, which operates the webserver, has access to the wordpress data and is actually the owner of this folder. Hence, perform

```bash
sudo chown -R www-data:www-data /var/www/html/wordpress
sudo chmod -R 755 /var/www/html/wordpress
```
