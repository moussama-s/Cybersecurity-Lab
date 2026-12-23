# Verification checklist

[Back to the project](../README.md)

Checked items describe observations recorded during the lab. Some sensitive evidence is excluded from the public documentation.

## Recorded observations

- [x] A · Documented the outcome of the local test account exercise.
- [x] A · Reviewed [KeePassXC encryption, key derivation and hardware options](password-security.md#vault-settings).
- [x] B · Verified [host-only connectivity](ssh.md#network-configuration).
- [x] B · Confirmed [Ed25519 public-key login](ssh.md#authentication).
- [x] B · Created a remote file, [transferred it with SCP and compared the displayed text](ssh.md#file-transfer-test).
- [x] C · Recorded [three active hosts](network-inventory.md#host-count) and identified the SSH service.
- [x] C · Distinguished the installed Debian release from the [inconclusive OS detection result](network-inventory.md#operating-system).

## Additional checks without recorded results

- [ ] Capture the server rejecting a password-only login.
- [ ] Compare checksums of the original file and the local copy.
- [ ] Confirm SSH availability after restarting the VM.
