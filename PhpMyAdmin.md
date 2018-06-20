# Installation of phpMyAdmin

Let's install phpmyadmin with

```bash
sudo apt-get update
sudo apt-get install phpmyadmin
```

During the installation, you will be prompted for some information. It will ask you which web server you would like the software to automatically configure. Since Nginx, the web server we're using, isn't one of the available options, you can just hit `TAB`, and then `ENTER` to bypass this prompt.

The next prompt will ask if you would like dbconfig-common to configure a database for phpMyAdmin to use. Select "Yes" to continue. You'll need to enter the database administrator password that you configured during the MySQL installation to allow these changes.

You will now be asked to choose and confirm a password for the phpMyAdmin application and its database (which will be created in this step). Choose and confirm a secure password and make note of it.

The installation will now complete. For the Nginx web server to find and serve the phpMyAdmin files correctly, we’ll need to create a symbolic link from the installation files to our Nginx document root directory:

```bash
sudo ln -s /usr/share/phpmyadmin /var/www/html
```

The installation will now complete. For the Nginx web server to find and serve the phpMyAdmin files correctly, we’ll need to create a symbolic link from the installation files to our Nginx document root directory:

```bash
sudo ln -s /usr/share/phpmyadmin /var/www/html
```

Finally, we need to enable the mcrypt PHP module, which phpMyAdmin relies on. This was installed with phpMyAdmin, so we’ll toggle it on and restart our PHP processor:

```bash
sudo phpenmod mcrypt
sudo systemctl restart php7.1-fpm
```

Remember to choose the correct php-fpm version for your system.

With that, our phpMyAdmin installation is now operational. To access the interface, go to your server's domain name or public IP address followed by /phpmyadmin in your web browser:

```
http://server_domain_or_IP/phpmyadmin
```

# Configuration of Nginx for PhpMyAdmin

We will configure the website such, that an access on port 80 will be redirected to port 443, to enforce an encrypted connection. Move to the folder where nginx contains all its access handling procedures for the websites and create a new file. Furthermore the subdomain phpmyadmin.<main-domain> will be used for the configuration.

```bash
cd /etc/nginx/sites-available
sudo nano phpmyadmin
```

and paste the following content into it:

```nginx
server {
    listen       80;
    server_name  phpmyadmin.enigma.home-webserver.de www.phpmyadmin.enigma.home-webserver.de;

    # redirect only to ssl side if the host is correct, otherwise return error.
    if ($host = "phpmyadmin.enigma.home-webserver.de"){
         rewrite ^ https://$server_name$request_uri? redirect;
    }

    if ($host = "www.phpmyadmin.enigma.home-webserver.de"){
         rewrite ^ https://$server_name$request_uri? redirect;
    }

    return 403;

    #rewrite ^ https://$http_host$request_uri? permanent;    # force redirect http to https
    #rewrite ^(.*) https://$server_name permanent;
}
```

`CTRL-X` and type in `y`. This is the access via port 80, i.e. via http protocol. Now write the actual ssl access

```bash
sudo nano phpmyadmin_ssl
```

and paste the following content

```nginx
server {
    listen 443 ssl;
    ssl_certificate /etc/nginx/ssl/nginx_ssl.crt;        # path to your cacert.pem
    ssl_certificate_key /etc/nginx/ssl/nginx_ssl.key;    # path to your privkey.pem
    server_name phpmyadmin.enigma.home-webserver.de www.phpmyadmin.enigma.home-webserver.de;

    # maximum file upload size is 4MB - change accordingly if needed
    client_max_body_size 32M;
    client_body_buffer_size 128k;

    # Although the certificate could be used for other subdomains, which will
    # be not certified anyway, the following check prevents any acceptance of
    # non matching subdomains otherwise stated in the servername:

    set $check_flag 0; # set the check flag to true if match is successful

    if ($host = "phpmyadmin.enigma.home-webserver.de"){
        set $check_flag 1;
    }

    if ($host = "www.phpmyadmin.enigma.home-webserver.de"){
        set $check_flag 1;
    }

    if ($check_flag = 0){
        return 403;
    }

    root /var/www/html/phpmyadmin;
    index index.php;

    # set expiration of assets to MAX for caching
    location ~* \.(ico|css|js)(\?[0-9]+)?$ {
            expires max;
            log_not_found off;
    }

    # Deny access to "hidden" files, including Apache's .htaccess files.
    location ~* (?:^|/)\. {
        deny all;
        access_log off;
        log_not_found off;
    }

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ /(libraries|setup) {
        deny all;
        return 404;
    }

    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_index index.php;
        include fastcgi.conf;
        fastcgi_pass unix:/var/run/php/php7.1-fpm.sock; # ADJUSTING THIS SOCKET IS VERY IMPORTANT!!
    }

}
```

Note that you have to adjust the correct path to the php-fpm socket (here php7.1-fpm.sock was present).


By creating symbolic links in the folder `/etc/nginx/sites-enabled` to the actual configuration, you will activate the current site definition:

```bash
sudo ln -s /etc/nginx/sites-available/phpmyadmin /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/phpmyadmin_ssl /etc/nginx/sites-enabled/
```

Check, whether the nginx settings are valid by

```bash
sudo nginx -s reload
```

# Generate SSL certificate with lets encrypt

As a last step, we need to generate the certificate with certbot, by using

```bash
sudo certbot --nginx -d phpmyadmin.enigma.home-webserver.de -d www.phpmyadmin.enigma.home-webserver.de
```

You will be asked two things:

- First if you want to redirect traffic to https. Choose [1] since we have already configured that.
- Second, (if needed) type in the required webaddress (i.e. webmaster@enigma.home-webserver.de but remember, this email should exist!!) and agree to the terms.

Now phpmyadmin is activated for ssl usage. Test this by entering the URL in the following website:

https://www.ssllabs.com/ssltest/index.html .


# References

[1] https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-with-nginx-on-ubuntu-16-04

[2] https://www.digitalocean.com/community/questions/a-working-phpmyadmin-nginx-conf