# MudClub: installation
for Linux systems - This should probably work also in other unices - there's an automated [mudclub-installer](https://github.com/iangullo/mudclub-installer/releases/tag/v0.1.0). Tested to work on **Debian 12** - appreciate any feedback on other installations (if any).

This installer performs the following operations:
 1. Pull the latest code from the main development branch to `/srv/rails/mudclub`.
 2. Create local `mudclub` user/group to manage the MudClub server.
 3. Create the required [PostgreSQL](https://www.postgresql.org/) database and user.
 4. Compile all necessary gems, assets and javascript packages.
 5. Configure [nginx](https://www.nginx.com/) to serve mudclub pages externally via HTTPS.
 6. Copy to scripts to launch/stop/udpate the MudClub server to `/usr/local/bin`.
 7. Attempt to install a 'mudclub' system service - using [pleaserun](https://github.com/jordansissel/pleaserun#readme).

And voilá: you should be able to load the MudClub site by accessing the server's IP address with any web browser.
  * Default User: "admin@mudclub.org"
  * Default Password: "mudclub-admin"

## Recommendations:
  * I strongly advise to get a valid DNS bound to access the server from the internet and .
  * If you wish to use **SSL** for _**increased security**_, check out the [Following instructions.](https://www.server-world.info/en/note?os=Debian_11&p=ssl&f=2).