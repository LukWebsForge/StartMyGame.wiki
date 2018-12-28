#### 1. Get the executable

Clone the repository and build it using `GO111MODULE=on go build ./...` or download a [precompiled release](https://github.com/LukWebsForge/StartMyGame/releases).

#### 2. Configuration

Because you don't want to read the whole configuration guide, here are some common configuration files:

Using DigitalOcean as provider:
```json
{
  "web": {
    "port": 8011,
    "cors_domain": "YourDomain"
  },
  "gmod": {
    "port": 27015,
    "rcon_password": "YourRconPassword",
    "check_interval": 5,
    "shutdown_after": 60
  },
  "cloud": {
    "provider": "DigitalOcean",
    "token": "YourDigitalOceanToken",
    "server_name": "ubuntu-ttt-1vcpu-1gb-fra1",
    "server_type": "s-1vcpu-1gb",
    "region": "fra1",
    "snapshot": "YourSnapshotName",
    "ssh_key": "YourSSHKey"
  }
}
```

Using Hetzner as provider:
```json
{
  "web": {
    "port": 8011,
    "cors_domain": "YourDomain"
  },
  "gmod": {
    "port": 27015,
    "rcon_password": "YourRconPassword",
    "check_interval": 5,
    "shutdown_after": 60
  },
  "cloud": {
    "provider": "Hetzner",
    "token": "YourHetznerToken",
    "server_name": "ubuntu-ttt-2gb-fsn1",
    "server_type": "cx11",
    "region": "fsn1",
    "snapshot": "YourSnapshotName",
    "ssh_key": "YourSSHKey"
  }
}
```

As you can see, there some values which begin with `Your`.

> You have to fill in these values, so here's a guide how:

_YourDomain_

The domain where your frontend (see step 3) should run.
(This is important to allow Cross-Origin-Requests)  
Example: `http://example.com`

_YourRconPassword_

The rcon password for GMod server.  
Take a look into your `server.conf` of your GMod server and search for the `rcon_password` variable.  
Example: `SuperSerectPassword`

_YourSSHKey_

The fingerprint of your ssh key which should be added to the server.  
Run the command to extract the fingerprint `ssh-keygen -l -E md5 -f ~/.ssh/id_rsa.pub`.  
Example: `55:7e:14:58:2a:be:66:67:48:e8:9e:e0:71:2d:b3:73`

_YourSnapshotName_

The name of your snapshot of the GMod server.  
If you don't have a snapshot, read [Prepare a GMod server](https://github.com/LukWebsForge/StartMyGame/wiki/Prepare-a-GMod-server).  
Example: `ubuntu-ttt-1vcpu-1gb-fra1`

_YourDigitalOceanToken_

The api token for your DigitalOcean account.  
Get it under the tab [API](https://cloud.digitalocean.com/account/api/tokens?i=5a857e) and click generate new token.  
Don't publish it anywhere.  
Example: `NqESa96oRnHg3qD7BN2qoBQ68igMBGXsS69sBNhvN3EqwoW7woSvXkn8FpvHKQtH`

_YourHetznerOceanToken_

The api token for your Hetzner account.  
Go into your project, click on 'Zugänge' and 'API-Tokens' and generate a new one  
Example: `NqESa96oRnHg3qD7BN2qoBQ68igMBGXsS69sBNhvN3EqwoW7woSvXkn8FpvHKQtH`

> That's it, you are ready to go!

If you want to dive deeper into the configuration, [read more here]().

#### 3. Web Frontend

To start your server and take a look at the status, you can use a web interface.

I've created one: [StartMyGameFront](https://github.com/LukWebsForge/StartMyGameFront)

Important: During the setup use the domain specified as _YourDomain_.