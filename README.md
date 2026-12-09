# B Media Android builds

Installable Android builds of B Media. This repository holds release APKs only; the application
source is not published here.

**Install 1.0.4.** It is 1.0.3 plus one change: when the server refuses a read, the app shows an
Arabic message at the top of the screen with a retry button and the name of the data that was
refused, instead of closing a second after the first screen.

| File | Edition | What it is |
| --- | --- | --- |
| BMedia-1.0.4.apk | Client (team members) | The app a member installs to browse, order and top up. |
| BMediaAdmin-1.0.4.apk | Admin | The same application with the admin panel enabled, for staff. |

Both are version 1.0.4 (versionCode 5) and signed with the same release key as 1.0.1, so they
install straight over it without uninstalling. Earlier releases stay where they are.

If the red message appears, copy the line that starts with the data names and send it: that names
exactly which read the server refused.

## Installing

1. Open the APK on the phone and allow installing from this source when Android asks.
2. If a build signed with a different key is already installed, uninstall it first.

The two editions have different package names (bmedia.team.com and bmedia.admin.com), so they can
be installed side by side.

## Checksums

```
c2361006d59026f0d71bcd011687d53852efbabeb4956b1ebef99eccb4cff575  BMedia-1.0.4.apk
a823a85cf41e2e300cfbdf73f3c4af6e102810f5702699b1e3299c2d086b85ca  BMediaAdmin-1.0.4.apk
```
