# B Media Android builds

Installable Android builds of B Media. This repository holds release APKs only; the application
source is not published here.

| File | Edition | What it is |
| --- | --- | --- |
| BMedia-1.0.1.apk | Client (team members) | The app a member installs to browse, order and top up. |
| BMediaAdmin-1.0.1.apk | Admin | The same application with the admin panel enabled, for staff. |

Both files are version 1.0.1 (versionCode 2) and are signed with the same release key, so a later
build installs over this one without uninstalling.

## Installing

1. Open the APK on the phone and allow installing from this source when Android asks.
2. If an older build signed with a different key is already installed, uninstall it first.

The two editions have different package names (bmedia.team.com and bmedia.admin.com), so they can
be installed side by side.

## Checksums

```
e407ebbee89bad995a3e3ac212e37a3e3919b1ce1f7795597e8f5abf3f245e4b  BMedia-1.0.1.apk
a17717c1799283eccca1cfa126173abed56628ee34bb3b50f398c093c16ef83f  BMediaAdmin-1.0.1.apk
```
