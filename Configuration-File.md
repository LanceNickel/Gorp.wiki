The C.U.M. global configuration parameters are stored in `/minecraft/cum.conf`. It is important that this file is not deleted or modified in any way outside of config changes. If this file is deleted or not valid, the C.U.M. may not work.

**Do not edit the CFG_VER parameter. This is used by the `cumupdate` utility to understand what changes, if any, need to be made to the configuration file.**

Below is a reference of all the parameters in the `cum.conf` file.

## GAMEVER
This is the game version all instances will run by default. This value can be overridden by [setting a custom JAR](https://github.com/LanceNickel/mc-cum/wiki/Changing-Individual-Server-Settings) in an individual server's run script.

This value is used by the `mcupdate` utility when searching for the latest stable version of Paper. It will look for the latest stable JAR file for the Minecraft version specified.

**Default: GAMEVER=1.19.3**



## RAM
This is the amount of RAM each server will use by default. This value can be overridden by [setting a custom RAM amount](https://github.com/LanceNickel/mc-cum/wiki/Changing-Individual-Server-Settings) in an individual server's run script.

This value is used by every server run.sh script when starting the server. If no custom value is set, this default global value will be used.

**Default: RAM=4G**



## DEST
This is the destination of world backups. When `mcbackup` is run, either manually or automatically during shutdown or restart, the compressed world files will be moved to this directory. By default, backups go to the same drive the server is on. If all you are worried about is world corruption or griefing, this is fine. However, this is **NOT** suitable for disaster recovery, as the backup is not stored on a separate machine.

For this reason, a global override for the backup destination can be set. Please ensure this directory is available at all times. The destination should be the folder you want all backups to be sent.

Each world will have a directory in this destination, and inside of this the backups are organized by year and month.

**Default: DEST=/minecraft/backups**