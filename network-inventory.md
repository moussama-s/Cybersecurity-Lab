# C · Private network inventory

[Back to the project](../README.md)

## Host count

Nmap reported **three active hosts** on the VirtualBox host-only network. This count reflects responses observed during the lab session.

![Inventory summary showing three hosts up out of 256 addresses](../screenshots/inventory.png)

## SSH service

The Debian VM exposed SSH on **TCP port 22**. Nmap identified **OpenSSH 10.0p2** and reported SSH protocol 2.0. The version string alone does not establish whether the installation is vulnerable.

![Service identification showing port 22 open and OpenSSH 10.0p2](../screenshots/service.png)

## Operating system

Several candidates received similar confidence scores. The last line of the output reports **no exact OS match**.

![Multiple operating system guesses with no exact match](../screenshots/os.png)

I knew the guest ran Debian 13 because I had installed it. I recorded that information as part of the VM configuration and left the network-based OS identification inconclusive.
