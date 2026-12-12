# passage-releases

Public Android downloads for Passage. This repo holds binaries, checksums and release notes only; the source is private.

Every APK here is signed with the Passage release key, whose certificate SHA-256 is:

`6C:E9:F0:D8:29:54:51:D9:BE:0E:AB:F9:6F:43:9B:E7:98:50:DD:8B:0B:CC:EE:E0:40:9E:87:CC:8F:1B:08:5D`

To check a download, run `apksigner verify --print-certs <file>.apk` and compare its certificate with the one above. Then compare the file's SHA-256 with `SHA256SUMS.txt` in the release.
