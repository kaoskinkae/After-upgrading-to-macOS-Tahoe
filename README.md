# Password rejected after upgrading to macOS Tahoe

> **Original work and credits**
>
> **mhaeuser** is credited for the workaround documented here. **Acidanthera** maintains [OcBinaryData](https://github.com/acidanthera/OcBinaryData/tree/master/Drivers), the upstream driver collection.

[![guide · Tahoe](https://img.shields.io/badge/guide-Tahoe-166b72?style=flat)](https://github.com/kaoskinkae/After-upgrading-to-macOS-Tahoe/releases) [![GitHub release downloads](https://img.shields.io/github/downloads/kaoskinkae/After-upgrading-to-macOS-Tahoe/total?label=downloads&color=385878)](https://github.com/kaoskinkae/After-upgrading-to-macOS-Tahoe/releases)

This OpenCore case concerns the **FileVault unlock screen during startup**. First identify where the password prompt appears. If macOS has already loaded and the regular login window rejects the password, this example may not apply.

The [upstream driver directory](https://github.com/acidanthera/OcBinaryData/tree/master/Drivers) and the [archived copy from this case](https://github.com/kaoskinkae/After-upgrading-to-macOS-Tahoe/releases/tag/v1.1) serve different purposes. Check the driver source and compatibility before testing.

## Prepare a recovery path

Keep your FileVault recovery key available privately. Verify that Recovery works and that you can restore the original EFI from a bootable USB drive or another operating system. Avoid changing the only working boot configuration.

## OpenCore configuration from this case

On a test EFI, the workaround paired these two changes.

1. Copy `apfs_aligned.efi` from [OcBinaryData](https://github.com/acidanthera/OcBinaryData/tree/master/Drivers) to `EFI/OC/Drivers/` and enable its entry under **UEFI → Drivers**.
2. Set **UEFI → APFS → EnableJumpstart** to `false` on that same EFI.

Check the configuration against your OpenCore release. Boot the test EFI and verify that the encrypted volume appears and unlocks with your existing credentials. If the volume disappears or startup fails, boot the original EFI.

This procedure changes APFS driver loading. It cannot reset a password or decrypt a volume without valid credentials.

<img width="1486" height="743" alt="Screenshot" src="https://github.com/user-attachments/assets/b6a36293-83ef-4112-81b7-b93387295bb3" />

<img width="1920" height="1080" alt="Screenshot" src="https://github.com/user-attachments/assets/dbfac8e6-80ce-4bd9-b1c4-834b41fdafd5" />

<img width="300" height="302" alt="mac-os-x-10-7-lion-features-the-all-new-filevault-2-removebg-preview" src="https://github.com/user-attachments/assets/0e3d27d7-6384-48f2-98bb-2c969b5657b1" />

[Verify the ZIP checksum](https://github.com/kaoskinkae/kaoskinkae/blob/main/CHECKSUMS.md#after-upgrading-to-macos-tahoe) · [Creator directory](https://github.com/kaoskinkae/kaoskinkae/blob/main/CREDITS.md)

[![GitHub · kaoskinkae | YouTube · Hackintosh España — More than a club...](https://raw.githubusercontent.com/kaoskinkae/kaoskinkae/main/assets/signature.svg)](https://www.youtube.com/channel/UC9ZWGmlQehkUruNIhNRYwBw)
