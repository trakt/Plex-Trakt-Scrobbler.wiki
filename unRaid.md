Open the Unraid terminal either through SSH or the Web interface http://[IP]/webterminal/

Make sure you stop the docker container before starting. 
 This is using the stock plex docker image plexinc/pms-docker but may work on 3rd party containers. 

Move into the Plex config folder.
* `cd '/mnt/user/appdata/PlexMediaServer/Library/Application Support/Plex Media Server/Plug-ins'`

Download the latest web tools and unzip it, then remove the archive
* `wget https://github.com/ukdtom/WebTools.bundle/releases/download/3.0.0/WebTools.bundle.zip`
* `unzip WebTools.bundle.zip`
* `rm WebTools.bundle.zip`

Now, add the port mappings for the Webtools UI to the docker container
* Go to the docker panel, click the plex icon, then "edit"
* " Add another Path, Port, Variable, Label or Device "
* `Type: Port
Name: Webtools
port: 33400`

After you click apply, the container will start. Navigate to the web tools portal and login http://[IP]/33400

Login with your plex credentials.

Open the "Unsupported AppStore" module by clicking UAS under tools on the left navigation.

Enter the Github url for Trakt plugin ("https://github.com/trakt/Plex-Trakt-Scrobbler") in the box labeled "Manual installation URL" and click the "Manual Installation" button. The Gear icon will spin for a while and when it stops it should appear if you click "Installed #" on the right side.

The "Trakt.tv" plugin should appear at Plex/Web -> Channels in about one minute. (but can vary depending on the speed of your system)

If the plugin doesn't appear after waiting a few minutes: the plugin may not be installed correctly, or has crashed on startup. Please post an issue here with the latest plugin log file for support.

Configure the plugin by clicking on the plugin settings button at Plex/Web -> Channels:


