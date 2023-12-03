
# Add Plex APT Repository and Import GPG Key

Execute the following commands to add the Plex APT repository to your system and import the repository's GPG key:

```bash
curl https://downloads.plex.tv/plex-keys/PlexSign.key | sudo apt-key add -
echo deb https://downloads.plex.tv/repo/deb public main | sudo tee /etc/apt/sources.list.d/plexmediaserver.list
```

# Update Package List and Install Plex Media Server

Update your package list and install the latest version of the Plex Media Server:

```sql
sudo apt update
sudo apt install plexmediaserver
```

# Verify Plex Service Status

To confirm that Plex is running, check the service status with:

```lua
sudo systemctl status plexmediaserver
```

You should see an output indicating that the Plex Media Server is active and running.

# Configure Plex Media Server

Create directories to store Plex media files:

```bash
sudo mkdir -p /opt/plexmedia/{movies,series}
```

Set the correct ownership for these directories. The Plex Media Server runs as the user 'plex', which requires read and execute permissions:

```bash
sudo chown -R plex: /opt/plexmedia
```

Note: You can choose any location to store media files, but ensure to set the correct permissions.

# Access Plex Server Configuration

To proceed with server configuration, open your web browser and navigate to:

```arduino
http://YOUR_SERVER_IP:32400/web
```

This address will redirect you to the Plex website for further configuration.
```