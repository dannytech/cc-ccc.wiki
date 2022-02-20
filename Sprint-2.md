# Deliverable Statement

Despite continued delays, this sprint I will be finishing infrastructure provisioning and connecting to my first peer, though this will likely happen later into the sprint than expected. I will also be setting up a DNS resolver once connected, which will allow me to use `.dn42` DNS names on the network.

Due to holdups from the previous sprint, I will be switching to a virtualized router for the time being. I will then connect this to the internet with a public IP using VLANs and a virtual switch.

# Objectives

* Production (virtual) Router Configured (VyOS)
* Public IP and other networking set up
* Connected to first peer using VPN & BGP
* DNS resolver configured as local DNS

# Project Plan

* [Project Board](https://github.com/dannytech/cc-ccc/projects/2#column-17120169)
* Documentation
  * [[Wireguard on VyOS|VyOS#wireguard]]
  * [[BGP on VyOS|VyOS#bgp]]
  * [[Peering]]
  * [[DNS]]