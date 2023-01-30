Each server instance contains a `run.sh` file. This file is responsible for starting the server and automatically restarting it in the event of a crash or other unexpected shutdown.

The `run.sh` file has two important parameters that can be changed: The JAR file that will be executed and the amount of RAM it will use.

By default, each of these values are inherited from global settings. The JAR file is inherited from `/minecraft/jars/latest`, a text file that is updated any time `mcupdate` is run.

The RAM global setting is located in `/minecraft/cum.conf`. Edit that file to change the amount of RAM each server instance will use by default.



## Before you start: Some important notes
* To preserve your options through updates, the update script looks at very specific lines to store your options. **Do NOT change what line the options are on!** The JAR option should be on line 32, and RAM should be on 42. (I promise I'll make the updater smarter at some point.)
* Setting custom JAR files will mean the server instance will not use the latest JAR file when `mcupdate` is run. Please accept the risk of using an potentially out of date or unsupported JAR file.
* Assigning too much RAM to a server can be just as bad as too little RAM. This is a good resource to determine how much you need: https://minecraft.fandom.com/wiki/Server/Requirements/Dedicated#Unix_(Linux,_BSD,_macOS)



## Custom JARs
Using custom JAR files allows one server instance to play a different version of Minecraft. For example, a modded Forge server or retro 1.0 server can be run, while allowing other instances to remain up to date.

To set a custom JAR:

1. First, download a JAR file and move it to `/minecraft/jars`.
2. Make the JAR executable by running `sudo chmod +x <jarfile>`.
3. Then, go to the server instance you want to change: `cd /minecraft/servers/<server>`
4. Edit that server's run.sh file with your favourite text editor (like Vim)
5. Edit the line beginning with `JAR=`. Change the value to the path to the JAR file. For example `JAR=/minecraft/jars/<jar>`



## Changing RAM
The process of for updating the RAM is similar to above, except you will edit the line beginning with `RAM=`.