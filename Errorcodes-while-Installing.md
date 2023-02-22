## Errorcodes:


**0x01**: `/var/setup/installer` was not copied to `/target/usr/bin/installer`
- Non Critical Error

**0x02**: `/var/setup/sumkpkg` was not copied to `/target/var/setup/sumkpkg`
- Critical Error: Needed for `desktopinstall` and `installer`

**0x03**: `/var/setup/desktopinstall` was not copied to `/target/usr/bin/desktopinstall`
- Critical Error when in 2Step Installation Mode
- Non Critical Eroor when in Full Installation Mode