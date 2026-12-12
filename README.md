# restic-exporter for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for restic-exporter 2.2.1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/ngosang/restic-exporter
Help / documentation: https://github.com/ngosang/restic-exporter
Source repository: https://github.com/fe2131-art/tos-restic-exporter
Publisher: fe2131-art

## Package contents

The submitted package (`restic-exporter-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `restic-exporter-fe2131art.lang`, `restic-exporter-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-restic-exporter#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-restic-exporter (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: as seeded, Restic Exporter reads only the local repository folder in the app data folder and nothing leaves the NAS. If you replace the location in repository.txt with a remote restic repository (for example S3, Backblaze B2, Azure, Google Cloud Storage, a restic REST server or SFTP) and put any backend keys in backend.env, the hourly collection connects only to that backend with your credentials to run snapshots, stats, check and locks, downloading repository metadata; this can incur cloud storage or egress charges. The repository password in restic-password.txt decrypts locally and is not sent as a password to cloud storage backends, although a REST server or SFTP login written in repository.txt is used to log in there. Nothing is sent to the exporter author or this package's publisher, and there is no telemetry. The metrics page at http://<NAS>:18977/metrics has no authentication and is plain HTTP: anyone who can reach the port can read backup hostnames, usernames, tags, snapshot times and sizes, so keep it on a trusted LAN only and never expose it to the internet.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: as seeded, Restic Exporter reads only the local repository folder in the app data folder and nothing leaves the NAS. If you replace the location in repository.txt with a remote restic repository (for example S3, Backblaze B2, Azure, Google Cloud Storage, a restic REST server or SFTP) and put any backend keys in backend.env, the hourly collection connects only to that backend with your credentials to run snapshots, stats, check and locks, downloading repository metadata; this can incur cloud storage or egress charges. The repository password in restic-password.txt decrypts locally and is not sent as a password to cloud storage backends, although a REST server or SFTP login written in repository.txt is used to log in there. Nothing is sent to the exporter author or this package's publisher, and there is no telemetry. The metrics page at http://<NAS>:18977/metrics has no authentication and is plain HTTP: anyone who can reach the port can read backup hostnames, usernames, tags, snapshot times and sizes, so keep it on a trusted LAN only and never expose it to the internet.
