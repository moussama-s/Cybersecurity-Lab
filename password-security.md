# A · Password security and KeePassXC

[Back to the project](../README.md)

## Test account

In a controlled exercise with John the Ripper, I recovered the demonstration password from a local test account’s hash. That result applies to this password only. I omitted the credential data and recovery output.

## Vault settings

I created a KeePassXC database for the lab and reviewed how the application protects a saved copy of the vault.

![KeePassXC database creation window with the name SAE1.01](../screenshots/vault.png)

The database wizard separates encryption from key derivation. The screenshot shows AES-256 for encryption and **Argon2d** selected for key derivation. I also reviewed **Argon2id**, visible in the menu. I did not benchmark either option.

![Advanced KDBX 4 settings showing Argon2d selected and Argon2id available](../screenshots/encryption.png)

The credentials screen also offers a key file and hardware challenge-response. I reviewed the YubiKey option without enrolling a physical device.

![KeePassXC key file and challenge-response options](../screenshots/challenge-response.png)

## What each control addresses

| Risk | Control | Limitation |
| --- | --- | --- |
| Password reuse | Generate and store a unique password for each service. | Access to the vault becomes critical. |
| Someone obtains a copy of the vault | Use a unique master passphrase and a memory-intensive key derivation function such as Argon2id. | A predictable master passphrase remains a weakness. |
| Someone learns the master passphrase | Add a hardware challenge-response requirement. | Losing the device can lock the owner out without a recovery plan. |
