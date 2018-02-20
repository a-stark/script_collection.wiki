# Setup the Odroid system

http://odroid.com/dokuwiki/doku.php?id=en:xu4_cloudshell2:software_settings

software guide 

https://wiki.odroid.com/accessory/add-on_boards/xu4_cloudshell2/software_settings

the official source

https://wiki.odroid.com/accessory/add-on_boards/xu4_cloudshell2/xu4_cloudshell2

A very general guide to get a lot of nice services on the odroid xu4 can be found here:

https://wiki.odroid.com/odroid-xu4/software/ubuntu_nas/03_nas_services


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

![](https://wiki.odroid.com/_media/en/raid_select.png?cache=)

There are four data storage modes on the CloudShell2: RAID 0, RAID 1, SPAN and PM. This means that the hard disks will be detected separately in PM mode.
To select the RAID mode, set the RAID Mode DIP Switch to the setting that you want, then apply power while pressing the RAID Setup Key button until booting is complete. 

## Set timezone/locale data

https://wiki.odroid.com/odroid-xu4/software/ubuntu_nas/01_basic_settings#set_timezonelocale_data

# Samba

https://wiki.odroid.com/odroid-xu4/software/ubuntu_nas/03_nas_services#samba

# Sabre/Dav

Own service for calender and contacts.

https://www.datamate.org/blog/eigener-caldav-server-mit-sabredav/


# Seafile installation under Ubuntu 16.04

https://blog.yumdap.net/seafile-mit-nginx-unter-ubuntu-einsetzen/

There is a nice tutorial from linodo but I some configuration option are not favourable (e.g. admin seafile user). Still a nice collection and guideline with lots of links to other tutorials.

https://linode.com/docs/applications/cloud-storage/install-seafile-with-nginx-on-ubuntu-1604/

https://linode.com/docs/applications/cloud-storage/install-seafile-with-nginx-on-ubuntu-1604/  

# OpenVPN configuration

https://wiki.odroid.com/odroid-xu4/software/ubuntu_nas/03_nas_services#build_a_ca_certificate_authority

# Install Certbot - Let's Encrypt

https://wiki.odroid.com/odroid-xu4/software/ubuntu_nas/05_ssl

# Webmin


