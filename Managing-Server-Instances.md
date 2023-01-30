A server instance is an individual Minecraft server with its own world saves, properties, plugins, whitelist, etc. This is useful for people who want to (and have powerful enough hardware) to run multiple servers.

A good use case example is a group of friends who host a public game server for anybody to join, but still want to have a private "V.I.P." server for themselves. Running multiple servers allows this.

The C.U.M. makes managing these instances simple.



## Creating an Instance
To create an instance, run `sudo mccreate <server>`

The server name can be any name within these requirements:
* A-z,0-9
* No spaces!

When an instance is created, a directory with it's name is created in `/minecraft/servers`

### Running a new instance for the first time
Running a new instance for the first time requires some special setup steps. It's quick, but required!

1. Once you created your new server instance, go to its location: `cd /minecraft/servers/<instance>`
2. Run the run script: `sudo ./run.sh`
3. The server will show errors. This is normal! Wait for the stop warning, then press any key to quit.
4. Use your favourite text editor (like Vim) to open eula.txt
5. Change eula=false to eula=true
6. Save your changes and quit the text editor
7. Now, start the server with sudo mcstart server

The server should now come alive!



## Deleting an instance
Once you're done with an instance, use `sudo mcdelete <server>` to delete it.

**THIS IS IRREVERSIBLE! PLEASE USE CAUTION, DO NOT DELETE THE WRONG INSTANCE BY ACCIDENT!**



## Running two instances at the same time
If you want to run two instances at the same time, there are a few considerations to make:

### System hardware
The two biggest limiting factors will be the amount of RAM and disk space on your system. A decent processor is also another requirement, typically something from the AMD Ryzen 3/5+ or Intel Core+ range. This will allow optimal CPU performance.

According to the Minecraft Wiki, at least 3GB of RAM is required for a server that will support 10-15 players.

Furthermore, you can tweak how much RAM each server uses by editing the run.sh file in each server. Learn more about that here.

### Port configuration
Each server must operate on a different port to allow players to connect to the individual servers. The default Minecraft Server port is 25565. This value can be changed for each server at `/minecraft/servers/<server>/server.properties`, specifically the `server-port` line.

Keep in mind that any port other than 25565 will require people connecting to the server to enter the port. For example, if a server's IP address is `192.168.0.25`, and the port you select is `25570` players on the local network must enter `192.168.0.25:25570`.

A good rule of thumb is to assign 25565 to your "public" or most popular server. This makes it easiest for the most people to join your server, as they do not need to enter the port after the IP address/URL.