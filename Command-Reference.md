## All commands
| Command | Description |
| --- | --- |
| `mcbackup <server>` | Backs up the specified server's world files |
| `mcstart <server>` | Starts the specified server |
| `mcstop <server>` | Takes a backup, gives a 30-second in-game warning, and shuts down the specified server |
| `mcrestart <server>` | Takes a backup, gives a 30-second in-game warning, and then restarts the specified server |
| `mccreate <server>` | Creates a new server instance with the name you enter. |
| `mcdelete <server>` | Deletes the specified server instance. |
| `mcupdate` | Checks MC Paper for the latest stable JAR file, downloads it, and then installs it |
| `mcpower` | Gives a 30-second in-game warning and shuts down every server. This **does not** take backups. |
| `cumupdate` | Updates the installation of C.U.M. |



## Backup
`mcbackup <server>`

This command takes a backup of a specified server's world files. It determines the world files based on the currently set world level name in server.properties

It will move all three world directories (overworld, nether, and end) to a temporary directory, compress them, and then move them to the backup destination.

The backup destination, by default, is located at `/minecraft/backups/`. An easy configuration file for this is coming soon.



## Start
`mcstart <server>`

This command starts the specified server. It creates a screen session named the same as the server name, and then executes `run.sh` within that screen.

The `run.sh` file must be located in all server root directories, `/minecraft/<server>/run.sh`.

Please do not edit or delete the run.sh file. Configuration options are coming soon.



## Stop
`mcstop <server>`

This command stops the specified server. It takes a backup, then gives a 30-second in-game warning via the chat before the server is stopped. It will then wait for the server to finish up and then close the screen session.


`mcstop <server> fast`

This command is the same as the first, but **does not** take a backup. This can save considerable time for larger worlds when only a quick shut down is desired.


`mcstop <server> now`

This command does not even give a warning, it just immediately shuts the server down.



## Restart
`mcrestart <server>`

This command works much in the same way the stop command does:

`mcrestart <server> fast`

`mcrestart <server> now`



## Create & Delete Server Instances
`mccreate <server>`

`mcdelete <server>`

Server instances are individual servers with their own world save, properties, whitelists, etc. Learn more about server instances.



## MC Update
`mcupdate`

This command uses the API the Paper team provides to determine the latest stable JAR file available for a given game version.

Once the latest JAR file is downloaded, it's sha256 checksum is tested, and if it passes it will be give execution rights and be moved to the `/minecraft/jars` folder.

It will also update `/minecraft/jars/latest` to reflect the name of the latest JAR files. All servers, by default, will look here at each startup to ensure they are up-to-date. An easy way to override this is coming.



## C.U.M. Update
`cumupdate`

This command clones the main branch of this very repository. It will then replace all command files located in /bin with the newer versions. Then, it will evaluate the version of your config file and add new options, if relevant. It will also update the 'run.sh' files within each server, to ensure it is also up-to-date.

Please remember, **the only files that can be edited are `/minecraft/cum.conf` and each individual server's `run.sh` file**. Still then, there are limitations. The `run.sh` files will be completely overwritten, preserving only a custom JAR setting.



















