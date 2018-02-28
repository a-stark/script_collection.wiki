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

    listen 80;
    server_name wiki.enigma.home-webserver.de dokuwiki.enigma.home-webserver.de www.wiki.enigma.home-webserver.de www.dokuwiki.en$

    rewrite ^ https://$http_host$request_uri? permanent;    # force redirect http to https
}
```