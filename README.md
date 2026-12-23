[README.md](https://github.com/user-attachments/files/36779368/README.md)
# SAÉ 1.01 · Cybersecurity Lab

**Networks and Telecommunications · October 2026**

Could I still administer a Debian server and transfer files after disabling SSH password login? I built a two-interface VirtualBox lab to test that question. I connected from Kali Linux using an Ed25519 key, wrote a file on Debian and retrieved it with SCP.

![SCP completed the 44-byte transfer](screenshots/transfer.png)

The transfer reached 100%. I also read the file on both machines and compared the text. A separate password-only test would be needed to confirm that the server rejects password logins.

## Lab architecture

```mermaid
flowchart LR
    K["Kali Linux host"] -->|"SSH and SCP · TCP 22"| V["Host-only network · vboxnet0"]
    V --> D["Debian 13 VM · enp0s8"]
    D -->|"NAT · enp0s3"| M["Debian package repositories"]
```

The host-only adapter carried traffic between Kali and Debian. The NAT adapter gave Debian outbound access for package installation and updates.

## Project guide

| Lab | What I investigated | Main finding |
| --- | --- | --- |
| [A · Password security](docs/password-security.md) | How can a password vault protect stored credentials? | KeePassXC offers configurable key derivation and hardware challenge-response. |
| [B · SSH administration](docs/ssh.md) | Would key-based access support the full file transfer workflow? | The session opened and the 44-byte file arrived on Kali. |
| [C · Network inventory](docs/network-inventory.md) | What could I identify from the private network? | Three hosts responded. Nmap identified OpenSSH 10.0p2 and reported no exact OS match. |

[Review the verification checklist](docs/verification.md)

## About the screenshots

The figures are original lab captures or cropped excerpts. English captions explain the French test message. Some excerpts retain a lab username and private VirtualBox addresses. I excluded passwords, password hashes, key material and unrelated desktop content.
