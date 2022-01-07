## Setup steps
- Use binhex delugevpn docker template

- OpenVPN setup -- set `Endpoint` to any of the following: (the list is generated in the logs on startup)
```
[info] ca-toronto.privacy.network - ?
[info] ca-montreal.privacy.network - ?
[info] ca-vancouver.privacy.network - ?
[info] ca-ontario.privacy.network - 15-30MB/s
```

## Enable ssl
- Linux - Put deluge.cert.pem and deluge.key.pem in ~/.config/deluge/ssl/
- Windows - Put deluge.cert.pem and deluge.key.pem in %APPDATA%\deluge\ssl\

Then
- Enable https in the webui config.
- Restart the webui

Useful commands for linux:
- kill webUi


## Disable
- pex, dht, lsd

## References
- https://github.com/binhex/arch-delugevpn