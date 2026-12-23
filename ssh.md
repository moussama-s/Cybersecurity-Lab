# B · Remote administration with SSH and SCP

[Back to the project](../README.md)

## Network configuration

I used Kali Linux as the SSH client and ran Debian 13 in VirtualBox. The two virtual adapters served different purposes.

| Adapter 1 · NAT | Adapter 2 · Host-only |
| --- | --- |
| ![VirtualBox NAT adapter](../screenshots/nat.png) | ![VirtualBox host-only adapter on vboxnet0](../screenshots/host-only.png) |
| Outbound package downloads | SSH and SCP between the host and guest |

Debian reported both Ethernet interfaces as connected. I used the host-only interface, `enp0s8`, for the remote session.

![Debian interface status for enp0s3 and enp0s8](../screenshots/interfaces.png)

## Authentication

1. I checked IP connectivity between the VM and the host.
2. I installed OpenSSH Server on Debian and enabled the service at startup.
3. I authorized the Kali client’s Ed25519 public key on Debian. The private key stayed on Kali.
4. I confirmed public-key authentication in the verbose client log before disabling SSH password login.
5. I opened a fresh connection with password authentication disabled on the client.

![SSH client requesting public-key authentication followed by the Debian kernel banner](../screenshots/login.png)

The Debian banner shows that the session opened. The client option prevented password fallback in this session. A separate attempt using only a password would test whether the server enforces the restriction.

## File transfer test

**1. Write and read on Debian.** From the SSH session, I created `~/preuve-ssh.txt` and read it back. The French message means “File created remotely from Kali via SSH.”

![Remote file contents on Debian](../screenshots/remote.png)

**2. Copy to Kali.** I closed the session and retrieved the file with SCP, saving it locally as `~/preuve-debian.txt`. The client reported 44 bytes transferred.

![SCP progress line at 100 percent](../screenshots/transfer.png)

**3. Read the local copy.** The text matched the remote output. I also checked the remote hostname to distinguish Debian from my local Kali shell.

![Local file contents on Kali](../screenshots/local.png)

## Follow-up

The lab key had no passphrase. For continued use, I would protect it with a passphrase and use an SSH agent. I would also keep the VM console available during the password-only test and compare file checksums to verify the transfer byte for byte.
