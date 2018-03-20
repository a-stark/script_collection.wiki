# Backup tool for current ROM

The [website getdroidtips](https://www.getdroidtips.com/backup-complete-stock-custom-rom-using-twrp-recovery/) contains a nice description how to create a backup of the current ROM.


# TitaniumBackup

Enable the usage on external sd card, by a smart choice of a folder:

Some Apps like ES File Explorer asks you for granting rights for the SD Card.
For apps who don´t, like Titanium Backup works this solution:

"There is an elegant way of giving TitaniumBackup write access to the external sdcard, without having to forfeit security (as in method 3 below). Since the time of Android 4.3, Google uses a very clean security-solution by giving apps that request write access to external SD, permission only to their own folder – not to the entire card! In order to get TitaniumBackup to work without compromising security, you can simply create a folder on the external sdcard,using the following folder-structure: /storage/extSdCard/Android/data/com.keramidas.TitaniumBackup/
If you already have existing backups, move them with a file-explorer from their current place to: /storage/extSdCard/Android/data/com.keramidas.TitaniumBackup/ Lastly, go to the preferences of TitaniumBackup, choose “Backup folder location” and choose the above specified folder." 

Taken from here:
https://forums.geforce.com/default/topic/917126/write-to-external-sd-restriction-in-marshmallow/

# TWRP Backup

Full ROM Backup (which requires root access). 

Taken from:
https://www.getdroidtips.com/backup-complete-stock-custom-rom-using-twrp-recovery/