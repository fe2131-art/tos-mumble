# mumble for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for mumble 1.6.1001-0,
packaged unmodified from the official upstream Docker image.
Official site: https://www.mumble.info/
Help / documentation: https://github.com/mumble-voip/mumble-docker
Source repository: https://github.com/fe2131-art/tos-mumble
Publisher: fe2131-art

## Package contents

The submitted package (`mumble-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `mumble-fe2131art.lang`, `mumble-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-mumble#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the BSD-3-Clause licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-mumble (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry and performs no version or update check. Voice chat is its core function: Mumble clients connect inbound to this server on port 19642 (TCP+UDP) for voice and text chat; the server itself initiates no outbound connection. ACME is not used. The ICE interface listens on 127.0.0.1:6502 inside the container only. It runs as a non-root user (1000:1000) with the stock entrypoint. No join password by default: anyone who can reach the port can join, so keep it on a trusted LAN and set MUMBLE_CONFIG_SERVERPASSWORD to require one. The SuperUser password is randomly generated on first start into mumble-superuser-password.txt (600) in the app data folder. Voice needs TCP+UDP on the same port. No web UI — connect with a Mumble client. The TOS Open link is plain HTTP because this app has no web UI — the port serves the Mumble voice protocol over TLS, not a website; keep the port on a trusted LAN only. This package is not affiliated with or endorsed by the Mumble project.

## Licence

Upstream licence: BSD-3-Clause
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry and performs no version or update check. Voice chat is its core function: Mumble clients connect inbound to this server on port 19642 (TCP+UDP) for voice and text chat; the server itself initiates no outbound connection. ACME is not used. The ICE interface listens on 127.0.0.1:6502 inside the container only. It runs as a non-root user (1000:1000) with the stock entrypoint. No join password by default: anyone who can reach the port can join, so keep it on a trusted LAN and set MUMBLE_CONFIG_SERVERPASSWORD to require one. The SuperUser password is randomly generated on first start into mumble-superuser-password.txt (600) in the app data folder. Voice needs TCP+UDP on the same port. No web UI — connect with a Mumble client. The TOS Open link is plain HTTP because this app has no web UI — the port serves the Mumble voice protocol over TLS, not a website; keep the port on a trusted LAN only. This package is not affiliated with or endorsed by the Mumble project.
