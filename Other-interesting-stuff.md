# Coding Interview University

https://github.com/Kyle1117/coding-interview-university

# Where to find debian source

https://launchpad.net

# Wake on Lan with Linux

https://www.cyberciti.biz/tips/linux-send-wake-on-lan-wol-magic-packets.html

# OpenSSH on Windows with cygwin:

https://www.youtube.com/watch?v=DHAEsUL6rsw

http://www.security-plus.co/OpenSSH.txt



http://www.catonmat.net/blog/windows-through-ssh/

https://www.windowspro.de/wolfgang-sommergut/openssh-windows-10-aktivieren-powershell-remoting-nutzen

https://www.depicus.com/wake-on-lan/wake-on-lan-cmd

https://www.asus.com/de/support/FAQ/1009775/

https://www.sevenforums.com/network-sharing/14235-win7-firewall-wont-allow-ssh-ftp.html

http://vip.asus.com/forum/view.aspx?board_id=8&model=P2-P5945G&id=20070605143813890&page=1&SLanguage=en-us

https://www.cyberciti.biz/tips/linux-send-wake-on-lan-wol-magic-packets.html


# Forced reboot

It can happen that the php7.1-fpm process dies and will prevent the whole system from a "normal" reboot. To force a reboot apply

```bash
sudo systemctl reboot -ff
```

or if you want to shut off the whole system, then use

```bash
systemctl poweroff -ff
```

# Obtain used memory from php process

In [Adjusting child processes for PHP-FPM (Nginx)](https://myshell.co.uk/blog/2012/07/adjusting-child-processes-for-php-fpm-nginx/), it is described how to get the used RAM space from the php process. This method will show a use readable output

```bash
ps -eo size,pid,user,command --sort -size | awk '{ hr=$1/1024 ; printf("%13.2f Mb ",hr) } { for ( x=4 ; x<=NF ; x++ ) { printf("%s ",$x) } print "" }' | grep php-fpm
```

# Nextcloud stuff

How to set up synchronisation with nextcloud and Thunderbird:
https://www.hagenfragen.de/linux-tipps/kontakte-synchronisieren-owncloud-nextcloud-und-thunderbird.html


# Protecting the login with fail2ban

After checking out the authentification logs in `/var/log/auth.log` it showed that there are a lot of login attempts from outside. The following post is describing this issue.

https://serverfault.com/questions/847892/19-000-failed-root-password-attempts-in-auth-log-in-2-days/847893

To decreate the amount of logins, `fail2ban` is used. [The installtion and configuration is described here](https://ubuntu101.co.za/security/fail2ban/fail2ban-persistent-bans-ubuntu/).

# Understanding log file

This post helps understanding log file>
http://www.lostsaloon.com/technology/understanding-log-files-in-linux-where-to-look-when-things-go-wrong/

# Switch On/Off LCD screen

Save the following script 

```bash
#!/bin/bash
echo 0 > /sys/class/backlight/*/bl_power
```
to `lcd_on.sh` and 

```bash
#!/bin/bash
echo 1 > /sys/class/backlight/*/bl_power
```
to `lcd_off.sh`.

Then run `sudo crontab -e` to enter in the cronjobs

```
0 7 * * * bash /path/to/lcd_on.sh # switch LCD on at 7:00
0 0 * * * bash /path/to/lsd_off.sh # switch LCD off at 0:00
```

# Modify the heartbeat

To alter the behavior of the blue LED, which represents the heardbeat of the ordroid, you can use the following commands.

Turn off:
```bash
sudo su
sudo echo none > /sys/class/leds/blue\:heartbeat/trigger
exit
```

Turn on:
```bash
sudo su
echo default-on > /sys/class/leds/blue\:heartbeat/trigger
exit
```

Hearbeat (original state):
```bash
sudo su
sudo echo heartbeat > /sys/class/leds/blue\:heartbeat/trigger
exit
```