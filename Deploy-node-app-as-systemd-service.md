The procedure is based on [this SO-post](https://stackoverflow.com/questions/4018154/how-do-i-run-a-node-js-app-as-a-background-service). Further detail can be found in [this NoudeSource-Blog](https://nodesource.com/blog/running-your-node-js-app-with-systemd-part-1/).

For details on systemd, see [this DigitalOcean article](https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units).

## Enable proc

Make sure `#!/usr/bin/env node` is present on line 1 of the exec Node file (`bin/www`)

## Service-file

Create `dfki-cbr.service` like 

```Bash
[Unit]
Description=An app deploying a literature research approach

[Service]
ExecStart=/usr/bin/node /var/www/dfki-cbr/bin/www
Restart=always
#User=nogroup
# Note RHEL/Fedora uses 'nobody', Debian/Ubuntu uses 'nogroup'
#Group=nogroup
#Environment=PATH=/usr/bin:/usr/local/bin
Environment=NODE_ENV=production
WorkingDirectory=/var/www/dfki-cbr

[Install]
WantedBy=multi-user.target
```

and put it in `/etc/systemd/system/`.

## Systemctl

Start with `sudo systemctl start dfki-cbr`.

Check status with `systemctl status dfki-cbr`.

Check logs with `journalctl -u dfki-cbr`.

Enable to run on root with `systemctl enable dfki-cbr`. 

# Update web-app

```bash
> sudo systemctl stop dfki-cbr
> cd /var/www/dfki-cbr
> git pull origin master
> npm install
> sudo systemctl start dfki-cbr
```
