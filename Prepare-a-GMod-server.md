#### 1. Hosting Provider
Go the your hosting provider of choice and create a VPS.  
(Currently supported: [DigitalOcean](https://www.digitalocean.com/) and [Hetzner](https://www.hetzner.de/cloud))  
Try to use the smallest size as you can't downscale your disk.

#### 2. GMod Setup
Connect to your new VPS via ssh and setup a GMod server.

#### 3. Autostart
Let the GMod server start automatically on server start.  
To archive this, you can use `systemd`.  
This is very important because the StartMyGame application *doesn't connect via ssh* to the server and executes a command.

#### 4. Snapshot
Shutdown the server and create a snapshot.

#### 5. Deletion
If you want, you can now delete the server as you've got the snapshot.

Now you can [setup the application](https://github.com/LukWebsForge/StartMyGame/wiki/Setup-the-application)