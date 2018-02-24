# Setup the Odroid system

The following instruction guide was tested for Ubuntu 16.04.

http://odroid.com/dokuwiki/doku.php?id=en:xu4_cloudshell2:software_settings

software guide 

https://wiki.odroid.com/accessory/add-on_boards/xu4_cloudshell2/software_settings

the official source

https://wiki.odroid.com/accessory/add-on_boards/xu4_cloudshell2/xu4_cloudshell2

## The cloudshell2 fan

source code:
https://code.launchpad.net/~kyle1117/+junk/cloudshell2-fan

another fan control

https://github.com/crazyquark/xu4-cloudshell2-fancontrol/blob/master/cloudshell-lcd


## The LCD panel

configure HDMI and LCD panel to have display at the same time.
https://forum.odroid.com/viewtopic.php?f=93&t=15666

Github old source
https://github.com/mdrjr/cloudshell_lcd

operating LCD under cloudshell
https://forum.odroid.com/viewtopic.php?f=146&t=26311&start=50

switch between LCD and monitor screen
https://forum.odroid.com/viewtopic.php?f=95&t=26841#p188974

software steps for working LCD:
https://forum.odroid.com/viewtopic.php?f=147&t=27605&p=195896#p195895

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
Find ["date.timezone"](http://php.net/manual/de/timezones.europe.php) and change it to your location, i.e. to 

```php
date.timezone = 'Europe/Berlin'`
```
It may be commented out by default.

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

Finally, restart Nginx

```bash
sudo service nginx reload
```

## Operation test

 You can test whether it is operated properly or not by creating simple PHP information page.

```bash
echo "<?php phpinfo(); ?>" | sudo tee /var/www/html/index.php
```

And when you access to `http://{ODROID IP}/index.php`, then it shows you the information of PHP related things on your system. By default `http://{ODROID IP}` will show the information related to the NGINX server installation.

## Further references to LEMP

- [LEMP stack web server: Linux, NGINX, MariaDB, and PHP on the ODROID-HC1](https://magazine.odroid.com/article/lemp-stack-web-server-linux-nginx-mariadb-php-odroid-hc1/)
- 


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

```mysql
create database `ccnet-db` character set = 'utf8';
create database `seafile-db` character set = 'utf8';
create database `seahub-db` character set = 'utf8';

create user 'seafile'@'localhost' identified by 'seafile';
SET PASSWORD FOR 'seafile'@'localhost' = PASSWORD('cleartextpassword');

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

...

## Enabling SSL with Nginx

...

## Using seafile CLi

The overview of the command line interface of seafile can be found here:

https://seacloud.cc/group/3/wiki/seafile-cli-manual

## References for Seafile installation

- [Seafile mit Nginx unter Ubuntu einsetzen](https://blog.yumdap.net/seafile-mit-nginx-unter-ubuntu-einsetzen/)
- [How to Install and Configure Seafile on Ubuntu 16.04 Server](https://hostpresto.com/community/tutorials/how-to-install-and-configure-seafile-on-ubuntu-16-04-server/)
- There is a nice tutorial from linodo but I some configuration option are not favourable (e.g. admin seafile user). Still a nice collection and guideline with lots of links to other tutorials. https://linode.com/docs/applications/cloud-storage/install-seafile-with-nginx-on-ubuntu-1604/  


# OpenVPN configuration

https://wiki.odroid.com/odroid-xu4/software/ubuntu_nas/03_nas_services#build_a_ca_certificate_authority

# Install Certbot - Let's Encrypt

https://wiki.odroid.com/odroid-xu4/software/ubuntu_nas/05_ssl

# Webmin

http://www.webmin.com/

# Sabre/Dav

Own service for calender and contacts.

https://www.datamate.org/blog/eigener-caldav-server-mit-sabredav/
