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

# References

[1] https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-with-nginx-on-ubuntu-16-04