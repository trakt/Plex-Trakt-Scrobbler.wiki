**Table of Contents:**
 - **[Installation](#installation)**
	 - [Unsupported AppStore (v2)](#install-unsupported-appstore-v2)
	 - [Manual](#install-manual)
 - **[Fixes](#fixes)**
	 - [Permissions](#fix-permissions)

## Installation

### Install: Unsupported AppStore (v2)

1. Download the latest release of the WebTools plugin from [here](https://github.com/dagalufh/WebTools.bundle/releases/latest)

2. Extract the downloaded ZIP archive

    ```shell
    unzip WebTools.bundle.zip
    ```

3. Copy the `WebTools.bundle` folder to the `Plug-ins` folder on your system:

    ```shell
    sudo cp -r WebTools.bundle "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-ins/"
    ```

4. Restart Plex Media Server

     - **SysVinit**

        ```shell
        sudo /etc/init.d/plexmediaserver restart
        ```

     - **Systemd**

        ```shell
        sudo systemctl restart plexmediaserver
        ```

     - **Upstart**

        ```shell
        sudo initctl restart plexmediaserver
        ```

5. Open the WebTools interface at `http://<System IP>:33400` or `http://<System IP>:33443` and login with your Plex.tv account

6. Open the "Unsupported AppStore" module by clicking UAS under tools on the left navigation.

7. Enter the Github url for Trakt plugin ("https://github.com/trakt/Plex-Trakt-Scrobbler") in the box labeled "Manual installation URL" and click the "Manual Installation" button. The Gear icon will spin for a while and when it stops it should appear if you click "Installed #" on the right side.

8. The "Trakt.tv" plugin should appear at `Plex/Web -> Channels` in about one minute. *(but can vary depending on the speed of your system)*

    *If the plugin doesn't appear after waiting a few minutes: the plugin may not be installed correctly, or has crashed on startup. Please post an issue [here](https://github.com/trakt/Plex-Trakt-Scrobbler/issues) with the latest plugin [log file](https://github.com/trakt/Plex-Trakt-Scrobbler/wiki/Log-files) for support.*

9. Configure the plugin by clicking on the plugin settings button at `Plex/Web -> Channels`:

    ![](https://raw.githubusercontent.com/wiki/fuzeman/Plex-Trakt-Scrobbler/Installation/_assets/PlexWeb/settings.png)


### Install: Manual

1. Download the latest release of the Trakt.tv plugin

     - __Stable *(recommended)*__
        ```shell
        wget https://github.com/trakt/Plex-Trakt-Scrobbler/archive/master.zip -O Plex-Trakt-Scrobbler.zip
        ```

     - Beta
        ```shell
        wget https://github.com/trakt/Plex-Trakt-Scrobbler/archive/beta.zip -O Plex-Trakt-Scrobbler.zip
        ```

     - *Development*
        ```shell
        wget https://github.com/trakt/Plex-Trakt-Scrobbler/archive/develop.zip -O Plex-Trakt-Scrobbler.zip
        ```

2. Extract the downloaded ZIP archive

    ```shell
    unzip Plex-Trakt-Scrobbler.zip
    ```

3. Copy the `Trakttv.bundle` folder to the `Plug-ins` folder on your system:

    ```shell
    sudo cp -r Plex-Trakt-Scrobbler-*/Trakttv.bundle "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-ins/"
    ```

4. Restart Plex Media Server

     - **SysVinit**

        ```shell
        sudo /etc/init.d/plexmediaserver restart
        ```

     - **Systemd**

        ```shell
        sudo systemctl restart plexmediaserver
        ```

     - **Upstart**

        ```shell
        sudo initctl restart plexmediaserver
        ```

5. The "Trakt.tv" plugin should appear at `Plex/Web -> Channels` in about one minute. *(but can vary depending on the speed of your system)*

    *If the plugin doesn't appear after waiting a few minutes: the plugin may not be installed correctly, or has crashed on startup. Please post an issue [here](https://github.com/trakt/Plex-Trakt-Scrobbler/issues) with the latest plugin [log file](https://github.com/trakt/Plex-Trakt-Scrobbler/wiki/Log-files) for support.*

6. Configure the plugin by clicking on the plugin settings button at `Plex/Web -> Channels`:

    ![](https://raw.githubusercontent.com/wiki/fuzeman/Plex-Trakt-Scrobbler/Installation/_assets/PlexWeb/settings.png)


## Fixes

### Fix: Permissions

Copying the plugin into the `Plug-ins` folder may result in incorrect permissions on the `Trakttv.bundle` folder, permissions can be fixed with the following steps:

1. Determine the user + group which has ownership of Plex Media Server:

    ```shell
    stat --format '%U:%G' "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server"
    ```

2. Update ownership of the `Trakttv.bundle` folder

    ```shell
    sudo chown -R plex:plex "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-ins/Trakttv.bundle"
    ```

    *(Replace `plex:plex` with the output from step 1)*

3. Update permissions on the `Trakttv.bundle` folder

    ```shell
    sudo chmod -R 770 "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-ins/Trakttv.bundle"
    ```
