There are a few router OS's I considered, including those bundled with hardware, which were ultimately shot down due to underperforming hardware and a lack of features (for example, EdgeRouters have slow hardware and use a fork of VyOS with a subset of its features). Other options like Sophos UTM and Untangle were discarded because they are not freely available, at least not with the required feature set.

Other plain operating systems like Linux or FreeBSD might be more beneficial for automation purposes, but are otherwise more difficult to set up and centrally manage like VyOS and the others allow. The individual effort of using `iptables`, FRRouting, Wireguard, and persistent GRE tunnels is wrapped up into a single interface in the routing OS's considered below.

| Features | VyOS | pfSense | OpnSense |
|:--------:|:----:|:-------:|:--------:|
| BGP | [Yes](https://docs.vyos.io/en/crux/configuration/protocols/bgp.html) | Yes ([`frr` package](https://docs.netgate.com/pfsense/en/latest/packages/frr/bgp/index.html)) | Yes ([`frr` package](https://docs.opnsense.org/manual/dynamic_routing.html)) |
| Wireguard | [Yes](https://docs.vyos.io/en/crux/configuration/interfaces/wireguard.html) | No ([removed](https://docs.netgate.com/pfsense/en/latest/vpn/wireguard/index.html)) | Yes ([`os-wireguard` package](https://docs.opnsense.org/manual/how-tos/wireguard-client.html)) |
| GRE | [Yes](https://docs.vyos.io/en/crux/configuration/interfaces/tunnel.html) | [Yes](https://docs.netgate.com/pfsense/en/latest/interfaces/gre.html) | [Yes](https://docs.opnsense.org/manual/other-interfaces.html) |
| RPKI | Yes ([`1.3.x`+ branch](https://docs.vyos.io/en/equuleus/configuration/protocols/rpki.html)) | [Yes](https://docs.netgate.com/pfsense/en/latest/packages/frr/bgp/config-rpki.html) | No |
| Looking Glass | [Yes](https://github.com/gmazoyer/looking-glass) | [Yes](https://github.com/gmazoyer/looking-glass) | [Yes](https://github.com/gmazoyer/looking-glass) |

## Conclusion

Ultimately, there are only a few features that are required out of a router OS for this project. VyOS meets these requirements the best, pfSense may properly support them soon (but currently is missing proper Wireguard support), and OpnSense unfortunately does not meet the requirements, specifically completely lacking support for RPKI. It would still be good to work hands-on with these router OS's, but ultimately VyOS seems to be the best option moving forward, given its expansive feature set and powerful command-line configuration style.