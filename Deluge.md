## Setup steps
- Use binhex delugevpn docker template

- OpenVPN setup -- set `Endpoint` to any of the following: (the list is generated in the logs on startup)
```
[info] ca-toronto.privacy.network 
[info] ca-montreal.privacy.network 
[info] ca-vancouver.privacy.network 
[info] ca-ontario.privacy.network 
```

- enable ssl

## TOS byte
```
tos-minimize-delay 0x10/0x10
tos-maximize-throughput 0x08/0x08
tos-maximize-reliability 0x04/0x04
tos-minimize-cost 0x02/0x02
tos-normal-service 0x00/0x1e
```

## Disable
- pex, dht, lsd

## References
- https://github.com/binhex/arch-delugevpn