## Errorcodes:

**0x01**: `/var/setup/installer` was not copied to `/target/usr/bin/installer`
- Non Critical Error

**0x02**: `/var/setup/sumkpkg` was not copied to `/target/var/setup/sumkpkg`
- Critical Error: Needed for `desktopinstall` and `installer`

**0x03**: `/var/setup/desktopinstall` was not copied to `/target/usr/bin/desktopinstall`
- Non Critical Error

**0x03b**: `/var/setup/desktopinstall` was not copied to `/target/usr/bin/desktopinstall`
- Critical Error

## Troubleshooting:

1. Make sure you are using the latest ISO. When you are installing manually, consider using the "official" ISO.
2. Check if the Files that failed to copy actually exist, if not try download these files
3. Enable the Debug-mode with `setup --debug` (not supported for 2Step) and look for error-messages
4. When nothing above this helps, create an Issue via the Issue-Tab in Github
