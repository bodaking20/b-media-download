# B Media Android builds

Installable Android builds of B Media. This repository holds release APKs only; the application
source is not published here.

**Install 1.0.5.** It is 1.0.4 plus two things: the orders list, the top-up list and the wallet
ledger no longer ask the server to sort them (that needed an index this project does not have, and
without it the server refuses the read), and the red message now names the kind of failure next to
the data name.

| File | Edition | What it is |
| --- | --- | --- |
| BMedia-1.0.5.apk | Client (team members) | The app a member installs to browse, order and top up. |
| BMediaAdmin-1.0.5.apk | Admin | The same application with the admin panel enabled, for staff. |

Both are version 1.0.5 (versionCode 6) and signed with the same release key as 1.0.1, so they
install straight over it without uninstalling. Earlier releases stay where they are.

If the red message appears, copy the line that starts with the data names (it now includes the
failure kind) and send it: that names exactly which read the server refused, and why.

## Installing

1. Open the APK on the phone and allow installing from this source when Android asks.
2. If a build signed with a different key is already installed, uninstall it first.

The two editions have different package names (bmedia.team.com and bmedia.admin.com), so they can
be installed side by side.

## Checksums

```
1b9f89437028ede604fe562398fcb177a5fc63ede805ec1b2b9c081a4b31acc9  BMedia-1.0.5.apk
b9253a968e51907c083fa070de5ba0ca882ddaf9c2305f24716428e46bbb30a7  BMediaAdmin-1.0.5.apk
```
