# Introduction

Route Origin Authorization (ROA) is a method used to verify that routes are originating from the correct DN42 ASN, so that other members cannot take over those routes. The first stage of setting up ROA was adding `route` and `route6` objects to the [[DN42 Registry]], but to verify these an RTR server or RPKI cache is needed. RTR is the Resource Public Key Infrastructure (RPKI) to Router Protocol, which allows a BGP-enabled router to communicate with the RTR server in a standardized manner to validate route origins.

# Provisioning

First, I set up a new LXC container in Proxmox, which can be thought of as halfway between a VM and a Docker container. Like a VM, it has a full systemd runtime with many background services, but it uses the same containerization features exposed by the Linux kernel as Docker, making it significantly more lightweight than any VM. The default options besides the name were mostly OK, though I decided to upload an SSH key to avoid setting a root password.

[[https://github.com/dannytech/cc-ccc/blob/main/CCC-412/Sprint%201/Screenshots/ROA%20CT/roa-ct-step1.png|Hostname and user info]]

I also had to download an OS template from the Proxmox repositories by going to the `local` storage and clicking `Templates`. I chose to use Ubuntu Server 20.04, which is still well-supported and contains all the required packages for most applications.

[[https://github.com/dannytech/cc-ccc/blob/main/CCC-412/Sprint%201/Screenshots/ROA%20CT/roa-ct-step2.png|Ubuntu 20.04 template]]

Next, I left the container with the default 8GB root filesystem, which is plenty due to how lightweight containers are.

[[https://github.com/dannytech/cc-ccc/blob/main/CCC-412/Sprint%201/Screenshots/ROA%20CT/roa-ct-step3.png|Root filesystem]]

Similarly, the single CPU core should suffice for such a lightweight server.

[[https://github.com/dannytech/cc-ccc/blob/main/CCC-412/Sprint%201/Screenshots/ROA%20CT/roa-ct-step4.png|CPU cores]]

512MB is plenty of memory for a lightweight server like this, realistically most applications running in a container will not need more anyway.

[[https://github.com/dannytech/cc-ccc/blob/main/CCC-412/Sprint%201/Screenshots/ROA%20CT/roa-ct-step5.png|Memory and swap settings]]

Similarly, most of the default network settings were correct, although I did change to DHCP to get an IP while setting up the server. Later, this server will get a static IP.

[[https://github.com/dannytech/cc-ccc/blob/main/CCC-412/Sprint%201/Screenshots/ROA%20CT/roa-ct-step6.png|Network settings]]

DNS is also a non-issue, and simply inherits from the host. This may also be changed later.

[[https://github.com/dannytech/cc-ccc/blob/main/CCC-412/Sprint%201/Screenshots/ROA%20CT/roa-ct-step7.png|DNS domain and servers]]

Lastly, I finalized the settings and chose to start the container after its creation, then hit `Finish`.

[[https://github.com/dannytech/cc-ccc/blob/main/CCC-412/Sprint%201/Screenshots/ROA%20CT/roa-ct-step8.png|Finalizing]]

It took just a few seconds, and the container was created and then started, and accessible via SSH. I did not know its IP, but I found this by running `pct enter` on the Proxmox system, which creates a root session inside any container, then running `ip addr`.

[[https://github.com/dannytech/cc-ccc/blob/main/CCC-412/Sprint%201/Screenshots/ROA%20CT/roa-ct-step9.png|Done!]]