# Setup the Odroid system

The following instruction guide was tested for Ubuntu 16.04.

http://odroid.com/dokuwiki/doku.php?id=en:xu4_cloudshell2:software_settings

software guide 

https://wiki.odroid.com/accessory/add-on_boards/xu4_cloudshell2/software_settings

the official source

https://wiki.odroid.com/accessory/add-on_boards/xu4_cloudshell2/xu4_cloudshell2

## HDD integration

![](https://wiki.odroid.com/_media/en/raid_select.png)

There are four data storage modes on the CloudShell2: RAID 0, RAID 1, SPAN and PM. This means that the hard disks will be detected separately in PM mode.
To select the RAID mode, set the RAID Mode DIP Switch to the setting that you want, then apply power while pressing the RAID Setup Key button until booting is complete. 

If the system does not detect the two harddrives as one: <br />
It seems that if the disks were started in the PM Mode (which is default upon delivery), then PC has to be switched off, the USB connection has to be removed (unplug USB) and then PC has to be rebooted again. Check that no (external) hardwares at `/dev/sda` or `/dev/sdb` are present in 

```bash
sudo fdisk -l
```

Shutdown system again (`sudo shutdown now`) then apply power while pressing the RAID Setup Key button until booting is complete. Now it should work again.

### Choose partition table format

It will be assumed that the hdd is situated at `/dev/sda`. Open partition tool

```bash
sudo fdisk /dev/sda
```

Show the commands (m), <br />
create a new empty GPT partition table (g), <br />
add a new partition (n), <br />
choose partition number as default, <br />
choose first sector as default, <br />
choose last sector as default, <br />
verify the created partition table (v), <br />
and write the new partition and exit (w)

A reboot of the system applies the changes

```bash
sudo reboot
```

For larger hdd (about 4TB and above) the [GPT partition table](https://www.linux.com/learn/using-new-guid-partition-table-linux-goodbye-ancient-mbr) is recommended.  

### Format with ext4

The new partition table should be situated normally at `/dev/sda1`, therefore format it with ext4

```bash
sudo mkfs.ext4 /dev/sda1
```

### Mount hdd upon boot of the system

At first get the UUID number of the filesystem

```bash
sudo blkid
```

Copy the UUID number which is between the quotes and open the boot table file

```bash
sudo nano /etc/fstab
```

add there the line

```
UUID=<your-UUID-number> /mnt/hdd ext4 defaults 0 2
```

Save and exit (CTRL+x, y and ENTER) and create an access point for the hdd

```bash
sudo mkdir -p /mnt/hdd
```

Now to verify the mounting procedure perform an automated mounting

```bash
sudo mount -a
```

Now check out whether a lost+found folder can be found in the mounted place

```bash
cd /mnt/hdd
ll 
```

### Manual mount

To mount manually the content from e.g. `/dev/sda1` do

```bash
sudo mount /dev/sda1 /mnt/hdd
```

### Adjust ownership of hdd

Change the ownership to odroid user by

```bash
sudo chown odroid:odroid /mnt/hdd
```

Check whether permission settings are correct by creating a file

```bash 
echo "test" > new-test-file
cat new-test-file
``` 

Now reboot (`sudo reboot`) and check whether automount is working correctly.



## Set timezone/locale data

To set the [local timezone](https://wiki.odroid.com/odroid-xu4/software/ubuntu_nas/01_basic_settings#set_timezonelocale_data) type

```bash
sudo dpkg-reconfigure tzdata
```

Now, set the [language specification](https://wiki.odroid.com/odroid-xu4/software/ubuntu_nas/01_basic_settings#set_timezonelocale_data) to US english encoded in UTF-8

```bash
sudo locale-gen "en_US.UTF-8"
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
sudo dpkg-reconfigure locales
```

# Webserver - Building a LEMP stack (Linux, NGINX, MariaDB, PHP)

We will use the latest version of all the [LEMP components](https://wiki.odroid.com/odroid-xu4/software/building_webserver#build_a_lemp_stack_linux_nginx_mariadb_php).
Therefore we will add the release repositories to aplitude.

## PHP

To install PHP, you should add a repository for PHP in advance. And you can install latest PHP for ARM, version 7.1 or above.

```bash
sudo add-apt-repository ppa:ondrej/php
sudo apt-get update && sudo apt-get install php7.1-fpm
```

Once the installation is done, you should change timezone specified in a setting file of PHP.

```bash
sudo nano /etc/php/7.1/fpm/php.ini
```
Find ["date.timezone"](http://php.net/manual/de/timezones.europe.php), which should be under the category `[Date]` and change it to your location, i.e. to 

```php
date.timezone = 'Europe/Berlin'`
```
It may be commented out by default.

As a next step, increase [the maximal available child processes](https://myshell.co.uk/blog/2012/07/adjusting-child-processes-for-php-fpm-nginx/) from php-fpm pool. Open its config file 

```bash
sudo nano /etc/php/7.1/fpm/pool.d/www.conf
```

and increase the value as

```php
...
pm.max_children = 20
pm.start_servers = 15
pm.min_spare_servers = 10
pm.max_spare_servers = 25
...
```
which might be a good number for the odroid system. Restarting the php process with

```bash
sudo systemctl restart php7.1-fpm
```

will directly activate the setting.

Note, that in this example, version `7.1` of php was used. It might be possible that you have to adjust it for you.


In order to restart PHP-FPM automatically by detecting if children processes die within a determined period of time change the settings 

```bash
sudo nano /etc/php/7.1/fpm/php-fpm.conf
```

to

```php
emergency_restart_threshold = 5
emergency_restart_interval = 1m
process_control_timeout = 10s
```

Check [here](https://stackoverflow.com/questions/29111271/php5-fpm-static-dynamic-or-on-demand?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa) for further information.

Reload it with 

```bash
sudo servixe php7.1-fpm reload
```

## MariaDB

Official (or any) PPA for MariaDB based on ARM architecture is not available for now. You should just install it from the repository which is provided from Ubuntu. Their MariaDB packages will be slowly updated.
Additionally, you should install php-mysql package to interlock your MariaDB and PHP.

```bash
sudo apt-get update && sudo apt-get install mariadb-server mariadb-client php-mysql
```

You should set the language in MariaDB to use UTF-8 encoding.

```bash
sudo nano /etc/mysql/conf.d/mysql.cnf
```

Delete all the existing contents, and copy-paste a new contents below. 

```
# MariaDB-specific config file.
# Read by /etc/mysql/my.cnf
 
[client]
# Default is Latin1, if you need UTF-8 set this (also in server section)
default-character-set = utf8mb4
 
[mysqld]
#
# * Character sets
#
# Default is Latin1, if you need UTF-8 set all this (also in client section)
#
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci
character_set_server = utf8mb4
collation_server = utf8mb4_unicode_ci
```

As a last step, restart MariaDB

```bash
sudo service mysql restart
```

Now MariaDB has to be configured and you need to set the root password to access the database. Run therefore the installation script

```bash
sudo mysql_secure_installation
```

(remember the name mysql is here just for compatibility reasons to mariadb). In this you will be asked for your database root password (not the root password for the odroid system). If non is set (when you run the installation the first time) press ENTER. Follow the installation instructions, i.e.
- set a database root password
- remove anonymous user access to database (=> Yes)
- disallow root login remotely (=> Yes)
- remove test database and access to it (=> Yes)
- reload privilege table (=> Yes)

### Fix dying mysql service problem

It can be that during the usage of the server, the amount of RAM allocated by the mysql deamon (=> mysqld) will be not enough, which may cause the mysql service to fail. [According to this post](https://www.digitalocean.com/community/questions/mysql-server-keeps-stopping-unexpectedly), decreasing the allocated RAM memory will help here. That means, open the mariadb configuration file `sudo nano /etc/mysql/conf.d/mysql.conf` and add to the section [mysqld] the following 

```ini
[mysqld]
...

innodb_buffer_pool_size = 20M

```

Save and restart the mysql service with `sudo service mysql restart` and check the status `sudo service mysql service`. To see whether the variable was set correctly, enter the mysql command line via `sudo mysql` and perform the request

```sql
SHOW VARIABLES LIKE 'innodb_buffer_pool_size';
```

It should give you about the number, which was earlier specfied.

## NGINX

To install Nginx, you should add a repository for Nginx in advance. And you can install latest Nginx for ARM, version 1.12 or above. The branch from 'ondrej' follows latest NGINX Stable packages compiled against OpenSSL 1.0.2 for HTTP/2 support with ALPN.

```bash
sudo add-apt-repository ppa:ondrej/nginx
sudo apt-get update && sudo apt-get install nginx
```

And if you want to use it with PHP, server settings must be modified.

```bash
sudo mv /etc/nginx/sites-available/default /etc/nginx/sites-available/default.backup
sudo nano /etc/nginx/sites-available/default
```

Put below into the new default server file (or comment out the corresponding lines in the default config).

```php
server {
	listen 80 default_server;
	listen [::]:80 default_server;
 
	root /var/www/html;
 
	index index.html index.php;
 
	server_name _;
 
	location / {
		try_files $uri $uri/ =404;
	}
 
        # This option is important for using PHP.
	location ~ \.php$ {
		include snippets/fastcgi-php.conf;
		fastcgi_pass unix:/var/run/php/php7.1-fpm.sock;
	}
}
```

In order to avoid a possible hash bucket memory problem that can arise from adding additional server names, we will go ahead and adjust a single value within our `/etc/nginx/nginx.conf file`. Open the file now:

```bash
sudo nano /etc/nginx/nginx.conf
```

Within the file, find the server_names_hash_bucket_size directive. Remove the # symbol to uncomment the line:

```bash
http {
    . . .

    server_names_hash_bucket_size 64;

    . . .
}
```

Save and close the file when you are finished. Next, test to make sure that there are no syntax errors in any of your Nginx files:

```bash
sudo nginx -t
```


Finally, restart Nginx

```bash
sudo service nginx reload
```

The command

```bash
sudo nginx -s reload
```
will do the same.

## Operation test

 You can test whether it is operated properly or not by creating simple PHP information page.

```bash
echo "<?php phpinfo(); ?>" | sudo tee /var/www/html/index.php
```

And when you access to `http://{ODROID IP}/index.php`, then it shows you the information of PHP related things on your system. By default `http://{ODROID IP}` will show the information related to the NGINX server installation.

## Further references to LEMP

- [LEMP stack web server: Linux, NGINX, MariaDB, and PHP on the ODROID-HC1](https://magazine.odroid.com/article/lemp-stack-web-server-linux-nginx-mariadb-php-odroid-hc1/)
- 

# Certbot - Let's Encrypt - certificate for NGINX

## Installation of Certbot

This guide is a mixture of the references [official odroid guide](https://wiki.odroid.com/odroid-xu4/software/ubuntu_nas/05_ssl), [general SSL guide](https://www.digitalocean.com/community/tutorials/how-to-create-an-ssl-certificate-on-nginx-for-ubuntu-14-04) and the [official guide from seafile](https://manual.seafile.com/deploy/https_with_nginx.html).

Certbot is a Linux package of Let's Encrypt that is a Certificate Authority (CA) providing an SSL certificate for free.
Install Cerbot package after adding a appropriate PPA.

```bash
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update && sudo apt-get install certbot
sudo apt-get install python-certbot-nginx
```

The last one will install the nginx plugin.

Now we need to create the SSL Certificate. We can start off by creating a directory that will be used to hold all of our SSL information. We should create this under the Nginx configuration directory:

```bash
sudo mkdir /etc/nginx/ssl
```

Now that we have a location to place our files, we can create the SSL key and certificate files in one motion by typing:

```bash
sudo openssl req -x509 -nodes -days 3650 -newkey rsa:4096 -keyout /etc/nginx/ssl/nginx_ssl.key -out /etc/nginx/ssl/nginx_ssl.crt
```

or step by step

```bash
cd /etc/nginx/ssl
sudo openssl genrsa -out nginx_ssl.key 4096
sudo openssl req -new -sha256 -key nginx_ssl.key -out nginx_ssl.csr
sudo openssl x509 -req -sha256 -days 3650 -in nginx_ssl.csr -signkey nginx_ssl.key -out nginx_ssl.crt
```

You will be asked a series of questions. Before we go over that, let's take a look at what is happening in the command we are issuing:

- openssl: This is the basic command line tool for creating and managing OpenSSL certificates, keys, and other files.
- req: This subcommand specifies that we want to use X.509 certificate signing request (CSR) management. The "X.509" is a public key infrastructure standard that SSL and TLS adheres to for its key and certificate management. We want to create a new X.509 cert, so we are using this subcommand.
- x509: This further modifies the previous subcommand by telling the utility that we want to make a self-signed certificate instead of generating a certificate signing request, as would normally happen.
- nodes: This tells OpenSSL to skip the option to secure our certificate with a passphrase. We need Nginx to be able to read the file, without user intervention, when the server starts up. A passphrase would prevent this from happening because we would have to enter it after every restart.
- days 365: This option sets the length of time that the certificate will be considered valid. We set it for one year here.
- newkey rsa:2048: This specifies that we want to generate a new certificate and a new key at the same time. We did not create the key that is required to sign the certificate in a previous step, so we need to create it along with the certificate. The rsa:2048 portion tells it to make an RSA key that is 2048 bits long.
- keyout: This line tells OpenSSL where to place the generated private key file that we are creating.
-out: This tells OpenSSL where to place the certificate that we are creating.

As we stated above, these options will create both a key file and a certificate. We will be asked a few questions about our server in order to embed the information correctly in the certificate.

Fill out the prompts appropriately. The most important line is the one that requests the Common Name (e.g. server FQDN or YOUR name). You need to enter the domain name that you want to be associated with your server. You can enter the public IP address instead if you do not have a domain name.

The entirety of the prompts will look something like this:

```bash
Country Name (2 letter code) [AU]:DE
State or Province Name (full name) [Some-State]:BW
Locality Name (eg, city) []: Musterstadt
Organization Name (eg, company) [Internet Widgits Pty Ltd]:Enigma
Organizational Unit Name (eg, section) []:Enigma
Common Name (e.g. server FQDN or YOUR name) []:enigma.home-webserver.de
Email Address []:webmaster@enigma.home-webserver.de

A challenge password []:<your-password>
An optional company name []:Enigma
```

With this key, nginx can communicate via an encrypted connection.

## Creating a cron job

In order to perform a periodic renew (here every day checking at 05:01 in the morning) of the certificate a cron job can be established. The logfolder is chosen from letsencrypt, which requires root access. Therefore the cronjob is created for the root user. Open the crontab with

```bash
sudo crontab -e
```

and paste at the end

```bash
1 5 * * * /usr/bin/certbot renew --renew-hook 'service nginx reload' >> /var/log/letsencrypt/cron-update.log
```

The file `cron-update.log` was created prior to the script by using `sudo touch cron-update.log`

Alternatively, there is a small script, [periodic-letsencrypt-renew.sh](https://github.com/a-stark/script_collection/blob/master/odroid_xu4/periodic-letsencrypt-renew.sh), which uses a bit nicer log message. Then the crontab entry has to be replaced by this

```bash
1 5 * * 1 bash <path-to-directory>/periodic-letsencrypt-renew.sh >> /var/log/letsencrypt/cron-update.log
```

To reduce the overhead in logging, I reduce the renewal procedure to once a week (Monday on 05:01).



## Further references:

https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-14-04

# Samba

Install [Samba](https://wiki.odroid.com/odroid-xu4/software/ubuntu_nas/03_nas_services#samba) by:

```bash
sudo apt-get update
sudo apt-get install samba
```

Set the user odroid for samba and its password

```bash
sudo smbpasswd -a odroid
```

and configure the samba folders other should be able to see in the network in

```bash
sudo nano /etc/samba/smb.conf
```

A configuration file can look like

```conf
[OdroidHDD]
  comment = Odroid HDD
  path = /mnt/hdd
  valid users = your-user-name other-name1 other-name2 @your-group-name
  browseable=Yes
  writeable=Yes
#  only guest=no
  create mask=0775
  directory mask=0775
  public=no
# Tweaks
write cache size = 524288
getwd cache = yes
use sendfile = yes
min receivefile size = 16384
socket options = TCP_NODELAY IPTOS_LOWDELAY
```

In this file, find the line with

```conf 
   syslog = 0
```
(normally in the Debugging/Accounting section) and comment it out, since it is deprecated and add below that line

```conf
#   syslog = 0
  logging = syslog@1 /var/log/samba/log.%m
```

Then, increase the limit of file descriptors to 16384, which is the minimum for Windows systems (so that you will not obtain an "too many files open" message if filesystem is accessed with a Windows system, [more information here](https://serverfault.com/questions/509560/resolving-samba-testparm-message-rlimit-max-rlimit-max-8192-below-minimum-wi)).

```bash
ulimit -n 16384
```

To set this setting as default parameter open the security settings

```bash
sudo nano /etc/security/limits.conf
```

and paster at the end of the line

```
*              -       nofile         16384
```


Run a test to check whether the samba configuration is successful and without any errors, then restart the service.

```bash
sudo testparm
sudo service smbd restart
```

# Seafile installation under Ubuntu 16.04

## General information

Seafile is an open source secure cloud storage platform like Dropbox. It is based on python. You can easily create your own private cloud using Seafile.

Using Seafile you can easily synchronize your files and data with PC and mobile devices. You can manage your all data files from central location using it's web interface.

The main difference between Seafile and Dropbox is that Seafile is a self-hosted file sharing solution for private cloud applications.

Seafile provides lot's of features such as :

1. Public link sharing for uploading and downloading.
2. Support client side encryption.
3. Support version control, LDAP authentication and Two-factor authentication.
4. Antivirus and office web app integration.

## Create a seafile user

```bash
sudo adduser --gecos ',,,' --disabled-password --home /home/seafile seafile
```

In order to change to the seafile user, perform

```bash
sudo su seafile
```

This gives you the ability to check quickly, whether you have access to certain folders/files.

## Create databases for seafile

The [seafile installation](https://manual.seafile.com/deploy/using_mysql.html) requires that three components of Seafile Server need their own databases:

- ccnet server
- seafile server
- seahub

for each of those, we need to create a database and grand the user seafile access to it. The MariaDB database has to be configured prior to this step. See above.

Open the mysql command line tool by

```bash
sudo mysql
```

Now the [mysql commands](https://dev.mysql.com/doc/refman/5.7/en/mysql-commands.html) have to be used here. Type in line by line the following statement

```sql
create database `ccnet-db` character set = 'utf8';
create database `seafile-db` character set = 'utf8';
create database `seahub-db` character set = 'utf8';

create user 'seafile'@'localhost' identified by 'cleartextpassword';

GRANT ALL PRIVILEGES ON `ccnet-db`.* to `seafile`@localhost;
GRANT ALL PRIVILEGES ON `seafile-db`.* to `seafile`@localhost;
GRANT ALL PRIVILEGES ON `seahub-db`.* to `seafile`@localhost;

flush privileges;
exit
``` 

Replace `cleartextpassword` by the actual chosen password for the mysql user seafile.
Creating the databases prior to the seafile installation is quite crucial, since the `seafile` user, will not be equipped with `sudo` (admin) privileges (which is recommended). During the installation process a root access to mysql will be requested. Since the installation is done with the seafile server, those access cannot be granted during the installation (which would cause the installation to fail). Therefore, the databases have to be created before the installation of seafile.

## Prerequisites for the seafile server

The [seafile instructions](https://manual.seafile.com/deploy/using_mysql.html) require that the following packages to be installed on the system:

- python 2.7
- python-setuptools
- python-imaging
- python-ldap
- python-mysqldb
- python-urllib3
- python-memcache (or python-memcached)

Install the above mentioned packages by

```bash
sudo apt-get update
sudo apt-get install python
sudo apt-get install python2.7 libpython2.7 python-setuptools python-imaging python-ldap python-mysqldb python-memcache python-urllib3 python-pip python-dev libmemcached-dev zlib1g-dev python-requests memcached ffmpeg 
```

## Download and Installation of Seafile

Login as `seafile` user and move to the home directory with `cd`: 

```bash
sudo su seafile
cd
```

For odroid system get [the latest seafile version](https://github.com/haiwen/seafile-rpi/releases) for raspberry pi, since this can be used for arm7 processors. It is **NOT** possible to use the Ubuntu server installations.  The current version is 6.2.5.

```bash
wget https://github.com/haiwen/seafile-rpi/releases/download/v6.2.5/seafile-server_6.2.5_stable_pi.tar.gz
tar -xf seafile-server_*
mkdir installed
mv seafile-server_* installed
cd seafile-server-*
```

The installation script will configure seafile, run it by

```bash
bash setup-seafile-mysql.sh
```

The installation will ask for
- servername (choose a name for seafile server)
- server ip or domain (the domain of your server)
- seafile data dir (=> where data should be stored)
- fileserver port (8082 as default)
- Choose a way to initialize seafile database (=>remember, the mysql database were already created, so choose 2)
- mysql server host (choose default: localhost)
- mysql server port (choose default: 3306)
- mysql user for seafile (the name which was used in the database creation, so `seafile`)
- password for seafile mysql user (the password you have chosen in `cleartextpassword`).
- ccnet dabase name (=> ccnet-db)
- seafile dabase name (=> seafile-db)
- seahub dabase name (=> seahub-db)

If the setup is successful, you should get

```bash
-----------------------------------------------------------------
Your seafile server configuration has been finished successfully.
-----------------------------------------------------------------

run seafile server:     ./seafile.sh { start | stop | restart }
run seahub  server:     ./seahub.sh  { start <port> | stop | restart <port> }

-----------------------------------------------------------------
If you are behind a firewall, remember to allow input/output of these tcp ports:
-----------------------------------------------------------------

port of seafile fileserver:   8082
port of seahub:               8000

When problems occur, Refer to

        https://github.com/haiwen/seafile/wiki

for information.
```

## Run Seafile server the first time

As the `seafile` user cd to the folder `*\seafile-server-latest\` and start seafile and seahub

```bash
./seafile start
./seahub start
```

During the first start of seahub, you have to specify the email of the admin account.

And that is it! Seafile is installed. Test the installation of seafile by accessing the web-interface seahub like `http://{ODROID IP}:8000`

## Nginx configuration for Seafile

We will configure the website such, that an access on port 80 will be redirected to port 443, to enforce an encrypted connection. Move to the folder where nginx contains all its access handling procedures for the websites and create a new file

```bash
cd /etc/nginx/sites-available
sudo nano seahub
```

and paste the following content into it:

```bash
server {
    listen       80;
    server_name  seafile.enigma.home-webserver.de www.seafile.enigma.home-webserver.de;


    # redirect only to ssl side if the host is correct, otherwise return error.
    if ($host = "seafile.enigma.home-webserver.de"){
         rewrite ^ https://$server_name$request_uri? redirect;
    }

    if ($host = "www.seafile.enigma.home-webserver.de"){
         rewrite ^ https://$server_name$request_uri? redirect;
    }

    return 403;

    #rewrite ^ https://$http_host$request_uri? permanent;    # force redirect http to https
    #rewrite ^(.*) https://$server_name permanent;
}

```
`CTRL-X` and type in `y`. This is the access via port 80, i.e. via `http` protocol. Now write the actual ssl access

```bash
sudo nano seahub_ssl
```

and paste the following content

```bash
server {
    listen 443;
    ssl on;
    ssl_certificate /etc/nginx/ssl/nginx_ssl.crt;        # path to your cacert.pem
    ssl_certificate_key /etc/nginx/ssl/nginx_ssl.key;    # path to your privkey.pem
    server_name seafile.enigma.home-webserver.de www.seafile.enigma.home-webserver.de;

    # Although the certificate could be used for other subdomains, which will
    # be not certified anyway, the following check prevents any acceptance of
    # non matching subdomains otherwise stated in the servername:

    set $check_flag 0; # set the check flag to true if match is successful

    if ($host = "seafile.enigma.home-webserver.de"){
        set $check_flag 1;
    }

    if ($host = "www.seafile.enigma.home-webserver.de"){
        set $check_flag 1;
    }

    if ($check_flag = 0){
        return 403;
    }

    error_page 497  https://$host:$server_port$request_uri;
    ssl_session_timeout 5m;
    ssl_session_cache shared:SSL:5m;
    server_tokens off;

    location / {
        proxy_pass         http://127.0.0.1:8000;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Host $server_name;
        proxy_set_header   X-Forwarded-Proto https;
        proxy_read_timeout  1200s;
 
        access_log      /var/log/nginx/seahub.access.log;
        error_log       /var/log/nginx/seahub.error.log;

        # used for view/edit office file via Office Online Server
        client_max_body_size 0;
    }
 
    location /seafhttp {
        rewrite ^/seafhttp(.*)$ $1 break;
        proxy_pass http://127.0.0.1:8082;
        client_max_body_size 0;
        proxy_connect_timeout  36000s;
        proxy_read_timeout  36000s;
        proxy_send_timeout  36000s;
        send_timeout  36000s;

        proxy_request_buffering off;
    }
 
    location /seafdav {
        proxy_pass         http://127.0.0.1:8080;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Host $server_name;
        proxy_read_timeout  1200s;
 
        client_max_body_size 0;
        proxy_request_buffering off;
 
        access_log      /var/log/nginx/seafdav.access.log;
        error_log       /var/log/nginx/seafdav.error.log;
    }
 
    location /media {
        root /home/seafile/seafile-server-latest/seahub;
    }
 
    location /.well-known/acme-challenge/ {
        # If you attempt to apply a SSL certificate to the service that
        # hasn't website source file at the webroot(/var/www in general) path
        # like Transmission or Seafile
        # uncomment following code to specify a webroot path temporally
        # with referring to the example.
        #
        # Make sure that you've created a directory that is named same as the domain.
        # example) 
        # $ sudo mkdir -p /var/www/letsencrypt_temp/my-transmission.duckdns.org
        # root /var/www/letsencrpyt_temp/my-transmission.duckdns.org;
 
        #root /var/www/letsencrypt_temp/domain-name;
        allow all;
        default_type "text/plain";

        # hier das Verzeichnis angeben, in welches der letsencrypt-bot seine Verifikations-Dateien ablegt.
        alias /var/www/vhosts/seafile.domain.tld/.well-known/acme-challenge/;

    }
}
```

By creating symbolic links in the folder `/etc/nginx/sites-enabled` to the actual configuration, you will activate the current site definition.

```bash
sudo ln -s /etc/nginx/sites-available/seahub /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/seahub_ssl /etc/nginx/sites-enabled/
```

Check, whether the nginx settings are valid by

```bash
sudo nginx -s reload
```


Now we need to configure seafile for the TLS and the own website. In order to do this, login as `seafile` user

```bash
sudo su seafile
```

and do the following has to be adjusted

```bash
nano /home/seafile/conf/ccnet.conf
```

Correct in this file the service_url address, from where seahub can be accessed.

```bash
SERVICE_URL = http://seafile.enigma.home-webserver.de:8000
```

`CTRL + X` and `y` to save the changes.

Moreover, adjust the file

```bash
nano /home/seafile/conf/seahub_settings.py
```

by inserting

```bash
FILE_SERVER_ROOT = 'https://seafile.enigma.home-webserver.de/seafhttp'
SITE_BASE = 'https://seafile.enigma.home-webserver.de/'
```

Update the configuration of seafile fileserver is in the [fileserver] section of the file seafile.conf to local ip 127.0.0.1

```bash
nano /home/seafile/conf/seafile.conf
```

insert the text under the section [fileserver]:

```bash

[fileserver]
# bind address for fileserver
# default to 0.0.0.0, if deployed without proxy: no access restriction
# set to 127.0.0.1, if used with local proxy: only access by local
host = 127.0.0.1

# Set maximum upload file size to 200M.
max_upload_size=200

# Set maximum download directory size to 200M.
max_download_dir_size=200
```

Restart seafile and seahub and log out.

```bash
bash /home/seafile/seafile-server-latest/seafile.sh restart
bash /home/seafile/seafile-server-latest/seahub.sh restart
exit
```

## Generate SSL certificate with lets encrypt

As a last step, we need to generate the certificate with `certbot`, by using

```bash
sudo certbot --nginx -d seafile.enigma.home-webserver.de -d www.seafile.enigma.home-webserver.de
```

You will be asked two things:

First if you want to redirect traffic to https. Choose [1] since we have already configured that.

Second, (if needed) type in the required webaddress (i.e. `webmaster@enigma.home-webserver.de` but remember, this email should exist!!) and agree to the terms.

Now seafile is activated for ssl usage. Test this by entering the URL in the following website:

https://www.ssllabs.com/ssltest/index.html .

## Setup seafile start at system bootup

The [seafile documentation](https://manual.seafile.com/deploy/start_seafile_at_system_bootup.html) tells:

Create systemd service files with

```bash
sudo nano /etc/systemd/system/seafile.service
```

Paste the following content and save to file:

```bash
[Unit]
Description=Seafile
# add mysql.service or postgresql.service depending on your database to the line below
After=network.target mysql.service

[Service]
Type=forking
ExecStart=/home/seafile/seafile-server-latest/seafile.sh start
ExecStop=/home/seafile/seafile-server-latest/seafile.sh stop
RemainAfterExit=yes
User=seafile
Group=seafile

[Install]
WantedBy=multi-user.target
```

The seafile installation directory `/home/seafile` is used. Adjust your installation location. Here the `seafile` user is set to run the seafile scripts. 

And create the service for Seahub.

```bash
sudo nano /etc/systemd/system/seahub.service
```

with the content

```bash
[Unit]
Description=Seafile hub
After=network.target seafile.service
 
[Service]
Type=forking
# change start to start-fastcgi if you want to run fastcgi, however this is not recommended any more for php7.
ExecStart=/home/seafile/seafile-server-latest/seahub.sh start
ExecStop=/home/seafile/seafile-server-latest/seahub.sh stop
User=seafile
Group=seafile
RemainAfterExit=yes
 
[Install]
WantedBy=multi-user.target
```

Then you need to reload systemd's daemons by `systemctl daemon-reload`.

Now enable service start on system boot

```bash
sudo systemctl enable seafile.service
sudo systemctl enable seahub.service
```

## Using seafile CLi

The overview of the command line interface of seafile can be found here:

https://seacloud.cc/group/3/wiki/seafile-cli-manual

## References for Seafile installation

- [Seafile mit Nginx unter Ubuntu einsetzen](https://blog.yumdap.net/seafile-mit-nginx-unter-ubuntu-einsetzen/)
- [How to Install and Configure Seafile on Ubuntu 16.04 Server](https://hostpresto.com/community/tutorials/how-to-install-and-configure-seafile-on-ubuntu-16-04-server/)
- There is a nice tutorial from linodo but I some configuration option are not favourable (e.g. admin seafile user). Still a nice collection and guideline with lots of links to other tutorials. https://linode.com/docs/applications/cloud-storage/install-seafile-with-nginx-on-ubuntu-1604/  
- From the official [seafile wiki the mysql installation](https://manual.seafile.com/deploy/using_mysql.html).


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
        client_max_body_size 512M;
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

## Reference for Nextcloud

- Mostly the [original Odroid guide](https://wiki.odroid.com/odroid-xu4/software/ubuntu_nas/03_nas_services#nextcloud) was used.
- The official website gives also some good ideas about [nginx configurations](https://docs.nextcloud.com/server/13/admin_manual/installation/nginx.html).
- for the ssl certificate creation, [this guide was used](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-14-04).
- [This detailed nextcloud installation guide](https://decatec.de/home-server/nextcloud-auf-ubuntu-server-mit-nginx-mariadb-php-lets-encrypt-redis-und-fail2ban/) explains the whole installation process (in german).

# Cron job settings

Cron jobs give you the possibility to perform periodic operations (min. every minute). One has to distinguish between cron job which are executed by the user or by the root.

Checking out the cron job of the user can be done by

```bash
crontab -e
```

of from the admin (root) user by

```bash
sudo crontab -e
```

The [Crontab.guru](https://crontab.guru/) webpage is a very need website which helps in selecting the cronjob periodicity.

## Update the odroid

To keep the odroid up-to-date you can set up an auto update once every week and save the messages to a log file. The update messages are stored in the folder `/var/log/apt`, therefore, let's create there a file for that.

```bash
cd /var/log/apt
sudo touch periodic-update.log
```

Download the script which does the [periodic update](https://github.com/a-stark/script_collection/blob/master/odroid_xu4/periodic-update.sh) and save it in on the system.

By opening the crontabs as root you can insert at the bottom the text

```
0 3 * * 3 root bash /location/of/the/script >> /var/log/apt/periodic-update.log
```

The two options like -q and -y are used for a quite and logable output (-q, will not contain any progress information) and all the questions will be confirmed with yes (-y). More informations can be found in the [apt description](https://wiki.ubuntuusers.de/apt/apt-get/#apt-get-upgrade).

which will perform the update every Wednesday at 03:00 in the night.


## Perform a system reboot

From time to time, it seems that the odroid works reliably if the whole system is rebooted. By opening the crontabs as root you can insert at the bottom the text

```
0 4 * * 3 /sbin/shutdown -r now
```

which will reboot the system every Wednesday at 04:00. To obtain the log files from the last e.g. 5 reboots:

```bash
last reboot shutdown root
```

# OpenVPN configuration

https://wiki.odroid.com/odroid-xu4/software/ubuntu_nas/03_nas_services#build_a_ca_certificate_authority


# Webmin

http://www.webmin.com/

# Sabre/Dav

Own service for calender and contacts.

https://www.datamate.org/blog/eigener-caldav-server-mit-sabredav/

# Pin usage of odroid

Sources to check:

http://pi4j.com/pins/odroid-xu4.html

https://wiki.odroid.com/odroid-xu4/application_note/gpio/enhancement_30pins

https://wiki.odroid.com/odroid-xu4/application_note/gpio/enhancement_12pins

https://wiki.odroid.com/odroid-xu4/hardware/expansion_connectors#con_11_-_2x6_pins

https://wiki.odroid.com/odroid-xu4/hardware/hardware

http://www.hardkernel.com/main/products/prdt_info.php?g_code=G149742585471

https://dn.odroid.com/5422/ODROID-XU4/datasheets/Connectors/

https://www.amazon.de/Pin-Power-Connector-Pitch-20-St%C3%BCck/dp/B009KTOULC/ref=sr_1_7?ie=UTF8&qid=1521717039&sr=8-7&keywords=pins+2mm+pitch+connector

http://razzpisampler.oreilly.com/ch07.html

http://www.raspberry-projects.com/pi/programming-in-python/i2c-programming-in-python/using-the-i2c-interface-2

https://crontab.guru/#0_4_*_*_3

https://help.ubuntu.com/community/AutoWeeklyUpdateHowTo