# NextCloud

Another interesting server program is Nextcloud, which serves as your own personal cloud server. Since `nextcloud`
is written in php, it will be run by the `www-data` user. Therefore, we have to make sure, that this user has access to all the relevant paths. 

## Create Database for nextcloud

Nextcloud requires its own database in myqsl, therefore, let's create one for the user `nextcloud`. Login as root user for mysql (actually for mariadb):

```bash
sudo mysql -u root -p
```

and then perform

```sql
CREATE DATABASE `nextcloud-db`;
CREATE USER 'nextcloud'@'localhost' IDENTIFIED BY 'cleartextpassword';
GRANT ALL PRIVILEGES ON `nextcloud-db`.* TO 'nextcloud'@'localhost' IDENTIFIED BY 'cleartextpassword';
FLUSH PRIVILEGES;
exit
```

Replace `cleartextpassword` with your password for the database.

## Create directory for data storage on hdd

Move to the hdd and create there a folder related to nextcloud and transfer ownership to `www-data` user and group.

```bash
cd /mnt/hdd/
sudo chown -R www-data:www-data /mnt/hdd/nextcloud-data
```

## Install Nextcloud

Install at first necessary PHP related modules.

```bash
sudo apt install php7.1-gd php7.1-json php7.1-mysql php7.1-curl php7.1-mbstring php7.1-intl php7.1-mcrypt php-imagick php7.1-xml php7.1-zip php7.1-apcu
```

For a newer version of php (update 04.02.2024), make at first sure that you are obtaining the modules from the correct repo (also add the nginx config to it):

```bash
sudo add-apt-repository ppa:ondrej/php
sudo add-apt-repository ppa:ondrej/nginx
sudo apt update
```

and get then the right php version:
```bash
sudo apt-get install php8.2 php8.2-common php8.2-xml php8.2-cli php8.2-opcache php8.2-readline php8.2-fpm
```

Now you can list all available php versions and choose the one, which you would like to active:

```bash
sudo update-alternatives --config php
```


Move to the default folder from `www-data` and download latest version of [NextCloud](https://nextcloud.com/install/#instructions-server) and replace the URL accordingly):

```bash
cd /var/www/html
sudo wget https://download.nextcloud.com/server/releases/latest.zip
sudo unzip latest.zip
sudo rm latest.zip

sudo chown -R www-data:www-data /var/www/html/nextcloud
cd /var/www/html/nextcloud

```

The last steps ensure that ownership of the nextcloud file is correctly set.


## Configure Nginx for NextCloud


A good reference how the configuration should look like can be found here:
https://docs.nextcloud.com/server/13/admin_manual/installation/nginx.html

At first the handling for port 80

```bash
sudo nano /etc/nginx/sites-available/nextcloud
```

and past the following content

```nginx
server {
    listen       80;
    server_name  nextcloud.enigma.home-webserver.de www.nextcloud.enigma.home-webserver.de;


    # redirect only to ssl side if the host is correct, otherwise return error.
    if ($host = "nextcloud.enigma.home-webserver.de"){
         rewrite ^ https://$server_name$request_uri? redirect;
    }
    if ($host = "www.nextcloud.enigma.home-webserver.de"){
         rewrite ^ https://$server_name$request_uri? redirect;
    }
    return 403;

    #rewrite ^ https://$http_host$request_uri? permanent;    # force redirect http to https
    #rewrite ^(.*) https://$server_name permanent;
}
```

Then open the ssl file

```bash
sudo nano /etc/nginx/sites-available/nextcloud_ssl
```

The ssl configuration of nextcloud for nginx should look like this

```
upstream php-handler {
    server unix:/var/run/php/php7.1-fpm.sock;

    #server 127.0.0.1:9000;
    #server unix:/var/run/php5-fpm.sock;
}

server {
    listen 443 ssl http2;

    server_name nextcloud.enigma.home-webserver.de www.nextcloud.enigma.home-webserver.de;

    ssl_certificate /etc/nginx/ssl/nginx_ssl.crt;     # path to your fullchain certificate cacert.pem
    ssl_certificate_key /etc/nginx/ssl/nginx_ssl.key; # path to your private key privkey.pem

    set $check_flag 0; # set the check flag to true if match is successful

    if ($host = "nextcloud.enigma.home-webserver.de"){
        set $check_flag 1;
    }

    if ($host = "www.nextcloud.enigma.home-webserver.de"){
        set $check_flag 1;
    }

    if ($check_flag = 0){
        return 403;
    }


    # Add headers to serve security related headers
    # Before enabling Strict-Transport-Security headers please read into this
    # topic first.
    #add_header Strict-Transport-Security "max-age=15768000; includeSubDomains; preload;";
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";
    add_header X-Robots-Tag none;
    add_header X-Download-Options noopen;
    add_header X-Permitted-Cross-Domain-Policies none;

    # Path to the root of your installation
    root /var/www/html/nextcloud;

    location = /robots.txt {
        allow all;
        log_not_found off;
        access_log off;
    }

    # The following 2 rules are only needed for the user_webfinger app.
    # Uncomment it if you're planning to use this app.
    # rewrite ^/.well-known/host-meta /public.php?service=host-meta
    # last;

    #rewrite ^/.well-known/host-meta.json
    # /public.php?service=host-meta-json last;

    location = /.well-known/carddav {
      return 301 $scheme://$host/remote.php/dav;
    }
    location = /.well-known/caldav {
      return 301 $scheme://$host/remote.php/dav;
    }

    location /.well-known/acme-challenge { }

    location ^~ / {

        # set max upload size
        client_max_body_size 4G;
        fastcgi_buffers 64 4K;

        # Enable gzip but do not remove ETag headers
        gzip on;
        gzip_vary on;
        gzip_comp_level 4;
        gzip_min_length 256;
        gzip_proxied expired no-cache no-store private no_last_modified no_etag auth;
        gzip_types application/atom+xml application/javascript application/json application/ld+json application/manifest+json application/rss+xml application/vnd.geo+json application/vnd.ms-fontobject application/x-font-ttf application/x-web-app-manifest+json application/xhtml+xml application/xml font/opentype image/bmp image/svg+xml image/x-icon text/cache-manifest text/css text/plain text/vcard text/vnd.rim.location.xloc text/vtt text/x-component text/x-cross-domain-policy;

        # Uncomment if your server is build with the ngx_pagespeed module
        # This module is currently not supported.
        #pagespeed off;

        location / {
            rewrite ^ /index.php$uri;
        }

        location ~ ^/(?:build|tests|config|lib|3rdparty|templates|data)/ {
            deny all;
        }
        location ~ ^/(?:\.|autotest|occ|issue|indie|db_|console) {
            deny all;
        }

        location ~ ^/(?:index|remote|public|cron|core/ajax/update|status|ocs/v[12]|updater/.+|ocs-provider/.+)\.php(?:$|/) {
            fastcgi_split_path_info ^(.+\.php)(/.*)$;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            fastcgi_param PATH_INFO $fastcgi_path_info;
            fastcgi_param HTTPS on;
            #Avoid sending the security headers twice
            fastcgi_param modHeadersAvailable true;
            fastcgi_param front_controller_active true;
            fastcgi_pass php-handler;
            fastcgi_intercept_errors on;
            fastcgi_request_buffering off;
        }

        location ~ ^/(?:updater|ocs-provider)(?:$|/) {
            try_files $uri/ =404;
            index index.php;
        }

        # Adding the cache control header for js and css files
        # Make sure it is BELOW the PHP block
        location ~ \.(?:css|js|woff|svg|gif)$ {
            try_files $uri /index.php$uri$is_args$args;
            add_header Cache-Control "public, max-age=15778463";
            # Add headers to serve security related headers  (It is intended
            # to have those duplicated to the ones above)
            # Before enabling Strict-Transport-Security headers please read
            # into this topic first.
            # add_header Strict-Transport-Security "max-age=15768000;
            # includeSubDomains; preload;";
            add_header X-Content-Type-Options nosniff;
            add_header X-XSS-Protection "1; mode=block";
            add_header X-Robots-Tag none;
            add_header X-Download-Options noopen;
            add_header X-Permitted-Cross-Domain-Policies none;
            # Optional: Don't log access to assets
            access_log off;
        }

        location ~ \.(?:png|html|ttf|ico|jpg|jpeg)$ {
            try_files $uri /index.php$uri$is_args$args;
            # Optional: Don't log access to other assets
            access_log off;
        }
    }


}
```

UPDATE [29.09.2023]:
Use the symbolic link to the php socket, to avoid the adaptation of the newest version of the php version, i.e. instead of using the specific version of the php socket `php7.3-fpm.sock` use the generic one `php-fpm.sock`, which will point to the latest installed php version.


By creating symbolic links in the folder `/etc/nginx/sites-enabled` to the actual configuration, you will activate the current site definition.

```bash
sudo ln -s /etc/nginx/sites-available/nextcloud /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/nextcloud_ssl /etc/nginx/sites-enabled/
```

Check, whether the nginx settings are valid by

```bash
sudo nginx -s reload
```

## Generate for nextcloud a ssl certificate with lets encrypt

As a last step, we need to generate the certificate with `certbot`, by using

```bash
sudo certbot --nginx -d nextcloud.enigma.home-webserver.de -d www.nextcloud.enigma.home-webserver.de
```

You will be asked two things:

First if you want to redirect traffic to https. Choose [1] since we have already configured that.

Second, (if needed) type in the required webaddress (i.e. `webmaster@enigma.home-webserver.de` but remember, this email should exist!!) and agree to the terms.
...

Now nextcloud is activated for ssl usage. Test this by entering the URL in the following website:

https://www.ssllabs.com/ssltest/index.html .


## Adjust php config

We should let PHP-FPM knows the $PATH environment variable. Check the $PATH environment variable.

```bash
sudo printenv PATH
```
Remember the result from here.

Open the php config

```bash
sudo nano /etc/php/7.1/fpm/pool.d/www.conf
```

and find out the part about passing the environment variables.
Uncomment them and edit env[PATH] entity with referring the above results.

```php
...
; Pass environment variables like LD_LIBRARY_PATH. All $VARIABLEs are taken from
; the current environment.
; Default Value: clean env
env[HOSTNAME] = $HOSTNAME
env[PATH] = /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin
env[TMP] = /tmp
env[TMPDIR] = /tmp
env[TEMP] = /tmp
...
```

And open a php.ini file. 

```bash
sudo nano /etc/php/7.1/fpm/php.ini
```
Find out the OPcache related lines below and edit.

```php
opcache.enable=1
opcache.enable_cli=1
opcache.memory_consumption=128
opcache.interned_strings_buffer=8
opcache.max_accelerated_files=10000
opcache.revalidate_freq=1
opcache.save_comments=1
```

Reload php7.1-fpm service.

```bash
sudo service php7.1-fpm restart
```
## Set maximal upload size

The maximal upload size is set locally in the nginx config file, with the parameter `client_max_body_size 4G;`, see the file above.


## Add more trusted domains for Nextcloud

Sometimes your website can have some possible access points, i.e. it will contain subdomains, which are pointing to nextcloud (e.g. `www.your-site.com` or `your-site.com`). In order to add another trusted domain to nextcloud, open the nextcloud config file

```bash
sudo nano /var/www/html/nextcloud/config/config.php
```

and add to the array another entry `1` like:

```php
'trusted_domains' =>
array (
  0 => 'www.your-site.de',
  1 => 'your-site.de',
),
```

Replace the domain name with your name.

## Handle locked files

It can happen, that the server encounters an error and [some files are locked](https://github.com/nextcloud/server/issues/8514) and cannot be removed from the server. Then the client replies something like `Server replied : Locked`. In order to remove the locks open the config file of nextcloud 

```bash
sudo nano /var/www/html/nextcloud/config/config.php
```

and add the parameter

```php
'filelocking.enabled' => false,
```

Restart the php service by

```bash
sudo systemctl restart php7.1-fpm
```

And make a force sync from the client window (right click on the error/warning). REMEMBER TO DISABLE THE LOCK AGAIN BY SETTING

```php
'filelocking.enabled' => true,
```

## Access Nextcloud via WebDAV interface

The WebDAV is a very useful interface to access the data like a remote ftp file server by using the Nextcloud WebDAV interface. For windows system do the following:

Open the windows file explorer, right-click on `Computer` in the sidebar and choose the option `Add a network location`. Use for the webaddress the following pattern:

```
https://<your-domain.com>/remote.php/dav/files/USERNAME
```

Replace USERNAME by the username of the nextcloud user which you are going to connect to.

## Update Nextcloud

In case an error occured with the updater in the web interface, just perform the manual update with the command line interface tool. If it is not known to your system, then the absolute path has to be used:

```bash
sudo -u www-data php /var/www/html/nextcloud/occ upgrade
```

This has fixed at least my issues.

## Reference for Nextcloud

- Mostly the [original Odroid guide](https://wiki.odroid.com/odroid-xu4/software/ubuntu_nas/03_nas_services#nextcloud) was used.
- The official website gives also some good ideas about [nginx configurations](https://docs.nextcloud.com/server/13/admin_manual/installation/nginx.html).
- for the ssl certificate creation, [this guide was used](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-14-04).
- [This detailed nextcloud installation guide](https://decatec.de/home-server/nextcloud-auf-ubuntu-server-mit-nginx-mariadb-php-lets-encrypt-redis-und-fail2ban/) explains the whole installation process (in german).

## Check log file setting 

In nextcloud, you can use the command line tool occ to obtain the current log file configuration:

```
sudo -u www-data php occ log:file
```

note that either occ has to be registered in the system or you have to move to the nextcloud installation folder, e.g. to `cd /var/www/html/nextcloud` to perform the command.

To change rotation size of log file set

```
sudo -u www-data php occ log:file --rotate-size=50M
```

## Fix download limitation

Due to the problem, that you might run nextcloud on a 32bit system, some specific errors might occur, is you try to download a file larger than 2GB. To fix this open the Streamer.php file `sudo nano /var/www/html/nextcloud/lib/private/Streamer.php`

and change in the line

```php
46 	public function __construct(IRequest $request, int $size, int $numberOfFiles){ 
```

`int $size` to `$size`. This should do the job. The github link to this line can be found [here](https://github.com/nextcloud/server/blob/2e36069e24406455ad3f3998aa25e2a949d1402a/lib/private/Streamer.php#L46).

## Remove Signup link on the shared link sides

To remove the 'Sign up for a Nextcloud account' on the official nextcloud site, perform

```bash
sudo -u www-data php /var/www/html/nextcloud/occ config:system:set --type=bool --value=false simpleSignUpLink.shown

```



