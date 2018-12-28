Here's the full reference for the `config.json` file.

## web.port
The port where the API web server should run.

Example: `8011`

## web.cors_domain
The domain where the frontend should run.  
This allows Cross-Origin-Requests from the domain.

Example: `https://gmod.example.com`

## gmod.port
The port of the gmod rcon server.

Example: `27015`

## gmod.rcon_password
The password for the gmod rcon server.  
You can set it in your gmod configuration `server.cfg` using the option `rcon_password`

Example: `SuperSecurePassword`

## gmod.check_interval
The interval in minutes how of the application should check whether are player online. 

Example: `5`

## gmod.shutdown_after
After how many minutes should the server shutdown, if the whole no player is online?

Example: `60`


## web.port
The port where the API web server should run.

Example: `8011`


## cloud.provider
Can be `DigitalOcean` or `Hetzner`.

Example: `8011`

## cloud.token
The api token for your cloud provider.

How you get it depends on your cloud provider:
* [DigitalOcean](https://developers.digitalocean.com/documentation/v2/#authentication)
* [Hetzner](https://docs.hetzner.cloud/#overview-authentication)

Example: `hWWaK3wUhuNvvvp6s9Cf2L3dxTNu2Yw9vgVgSob9CuJvCB34Fe3Y3NbRjjsLmUJk`

## cloud.server_name
The server name of the cloud server.
Also used to check at the start whether a server with the name exists.

Example: `ubuntu-ttt-1vcpu-1gb-fra1`

## cloud.server_type
The type of the server.

Depends on your cloud provider:
* [DigitalOcean](https://developers.digitalocean.com/documentation/v2/#list-all-sizes)
* [Hetzner](https://docs.hetzner.cloud/#server-types-get-all-server-types)

Example: `s-1vcpu-1gb` (DO) or `cx11` (Hetzner)

## cloud.region
The region or location where the server should be created.

Depends on your cloud provider:
* [DigitalOcean](https://developers.digitalocean.com/documentation/v2/#list-all-regions)
* [Hetzner](https://docs.hetzner.cloud/#locations-get-all-locations)

Example: `fra1` (DO) or `fsn1` (Hetzner)

## cloud.snapshot
The name of your snapshot of the GMod server.

Example: `ubuntu-ttt-2gb-fsn1-1546007493`

## cloud.ssh_key
The fingerprint of your ssh key which should be added to the cloud server.

Command to find it out:  
`ssh-keygen -l -E md5 -f ~/.ssh/id_rsa.pub`

Example: `55:7e:14:58:2a:be:66:67:48:e8:9e:e0:71:2d:b3:73`