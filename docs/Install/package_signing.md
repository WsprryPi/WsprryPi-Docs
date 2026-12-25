# Package Signing and Verification

Use these fingerprints to check the WsprryPi APT archive keyring for Raspberry Pi OS. Check the fingerprints independently before running the RC.2.7 installer. After installation the keyring is at `/usr/share/keyrings/wsprrypi-archive-keyring.gpg`. For current installation instructions, see [Installing WsprryPi](index.md).

## Archive fingerprints

The primary key certifies the two signing subkeys. Either signing subkey can sign the archive metadata that APT uses to check package downloads.

**Primary key** · Expires 19 December 2036

`4AF5 9997 03D8 4086 E388 1119 F1FC 18BB 1890 DC46`

**Routine signing subkey** · Expires 22 June 2028

`02F2 4037 ECC7 75EC 9975 5A4C EB6D 6A4B 6306 3E32`

**Reserve signing subkey** · Expires 22 December 2028

`B79A ACD9 48BD 04B0 7DAF CA57 1A06 8FAD 97F3 FD53`

## Check the public keyring

1. Compare the three fingerprints above with the [WsprryPi signing record on GitHub](https://github.com/WsprryPi/WsprryPi/blob/d20eba499b7d2e7345f1cd50d40d588c4ae11c82/docs/development/apt-signing-recovery.md#trust-and-custody). Stop if the records disagree.
2. Download the [pinned public keyring](https://raw.githubusercontent.com/WsprryPi/WsprryPi/263c4b8a5103ea08e2345374747a8016f45a61a2/scripts/apt/wsprrypi-archive-keyring.gpg) as `wsprrypi-archive-keyring.gpg`. In that directory, run the following [GnuPG command](https://www.gnupg.org/documentation/manuals/gnupg/Operational-GPG-Commands.html). It displays the keys without importing them.

   ```bash
   gpg --show-keys \
     --with-subkey-fingerprint \
     wsprrypi-archive-keyring.gpg
   ```

3. Check the fingerprint under `pub` against the primary key and each fingerprint under `sub` against the two signing subkeys. Compare all 40 characters, ignoring spaces. The name, email address, or last few characters alone cannot identify a key.

If a key is missing, unexpected, expired, or revoked, or any fingerprint differs, **stop before installing or updating**. Keep APT signature checks enabled. Report the discrepancy to [security@wsprrypi.net](mailto:security@wsprrypi.net) with the source URL and public fingerprints. Never send private keys, passphrases, or PINs.
