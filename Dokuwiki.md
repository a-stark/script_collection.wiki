# Installation of Dokuwiki

## Nginx configuration for Dokuwiki

We will configure the website such, that an access on port 80 will be redirected to port 443, to enforce an encrypted connection. Move to the folder where nginx contains all its access handling procedures for the websites and create a new file. Furthermore the subdomain `dokuwiki.<main-domain>` will be used for the configuration.

```bash
cd /etc/nginx/sites-available
sudo nano dokuwiki
```

and paste the following content into it:

```nginx
server {
    listen       80;
    server_name  dokuwiki.enigma.home-webserver.de www.dokuwiki.enigma.home-webserver.de;

    # redirect only to ssl side if the host is correct, otherwise return error.
    if ($host = "dokuwiki.enigma.home-webserver.de"){
         rewrite ^ https://$server_name$request_uri? redirect;
    }

    if ($host = "www.dokuwiki.enigma.home-webserver.de"){
         rewrite ^ https://$server_name$request_uri? redirect;
    }

    return 403;

    #rewrite ^ https://$http_host$request_uri? permanent;    # force redirect http to https
    #rewrite ^(.*) https://$server_name permanent;
}
```

`CTRL-X` and type in `y`. This is the access via port 80, i.e. via http protocol. Now write the actual ssl access

```bash
sudo nano dokuwiki_ssl
```

and paste the following content

```nginx
server {
    listen 443 ssl;
    ssl_certificate /etc/nginx/ssl/nginx_ssl.crt;        # path to your cacert.pem
    ssl_certificate_key /etc/nginx/ssl/nginx_ssl.key;    # path to your privkey.pem
    server_name dokuwiki.enigma.home-webserver.de www.dokuwiki.enigma.home-webserver.de;

    # maximum file upload size is 4MB - change accordingly if needed
    client_max_body_size 32M;
    client_body_buffer_size 128k;

    # Although the certificate could be used for other subdomains, which will
    # be not certified anyway, the following check prevents any acceptance of
    # non matching subdomains otherwise stated in the servername:

    set $check_flag 0; # set the check flag to true if match is successful

    if ($host = "dokuwiki.enigma.home-webserver.de"){
        set $check_flag 1;
    }

    if ($host = "www.dokuwiki.enigma.home-webserver.de"){
        set $check_flag 1;
    }

    if ($check_flag = 0){
        return 403;
    }

    root /var/www/html/dokuwiki;
    index doku.php;

    location / { try_files $uri $uri/ @dokuwiki; }

    location @dokuwiki {
        rewrite ^/_media/(.*) /lib/exe/fetch.php?media=$1 last;
        rewrite ^/_detail/(.*) /lib/exe/detail.php?media=$1 last;
        rewrite ^/_export/([^/]+)/(.*) /doku.php?do=export_$1&id=$2 last;
        rewrite ^/(?!lib/)(.*) /doku.php?id=$1&$args last;
    }

    location ~ ^/.*\.php$ {
        if (!-f $request_filename) { return 404; }
        include        fastcgi_params;
        fastcgi_param HTTPS on;
        fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param REDIRECT_STATUS 200;
        fastcgi_param  PATH_INFO        $uri;
        fastcgi_pass unix:/var/run/php/php7.1-fpm.sock;   # ADJUSTING THIS SOCKET IS VERY IMPORTANT!!
    }


    # Block access to data folders
    location ~ /(conf|bin|inc)/ {
        deny all;
    }
    location /data/ {
        internal;
    }

    # Block access to .htaccess files
    location ~ /\.ht {
        deny  all;
    }
}
```

By creating symbolic links in the folder `/etc/nginx/sites-enabled` to the actual configuration, you will activate the current site definition.

```bash
sudo ln -s /etc/nginx/sites-available/dokuwiki /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/dokuwiki_ssl /etc/nginx/sites-enabled/
```

Check, whether the nginx settings are valid by

```bash
sudo nginx -s reload
```

## Generate SSL certificate with lets encrypt

As a last step, we need to generate the certificate with certbot, by using

```bash
sudo certbot --nginx -d dokuwiki.enigma.home-webserver.de -d www.dokuwiki.enigma.home-webserver.de
```

You will be asked two things:

- First if you want to redirect traffic to https. Choose [1] since we have already configured that.
- Second, (if needed) type in the required webaddress (i.e. webmaster@enigma.home-webserver.de but remember, this email should exist!!) and agree to the terms.

Now dokuwiki is activated for ssl usage. Test this by entering the URL in the following website:

https://www.ssllabs.com/ssltest/index.html .