# B Media Android builds

Installable Android builds of B Media. This repository holds release APKs only; the application
source is not published here.

**Install 1.0.2.** It is the same app as 1.0.1 plus one thing: if the app stopped on the previous
run, it shows what it reported on the first screen, with a share button. That is how a crash gets
read without a cable.

| File | Edition | What it is |
| --- | --- | --- |
| BMedia-1.0.2.apk | Client (team members) | The app a member installs to browse, order and top up. |
| BMediaAdmin-1.0.2.apk | Admin | The same application with the admin panel enabled, for staff. |

Both are version 1.0.2 (versionCode 3) and signed with the same release key as 1.0.1, so they
install straight over it without uninstalling. The 1.0.1 files on the previous release still work
and stay there.

## Installing

1. Open the APK on the phone and allow installing from this source when Android asks.
2. If a build signed with a different key is already installed, uninstall it first.

The two editions have different package names (bmedia.team.com and bmedia.admin.com), so they can
be installed side by side.

## Checksums

```
21e41f38047133f727dbfa26212e5abc4fd9cd7f0a7e03aa16b4eeb79d6ca2b8  BMedia-1.0.2.apk
8b7fb686d24eebe4f339cbed474ea89188991a46676c7cef3bb81d0cebdf7555  BMediaAdmin-1.0.2.apk
```
