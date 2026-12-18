# webui-manager for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for webui-manager 1.3.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/nullata/webui-manager
Help / documentation: https://github.com/nullata/webui-manager
Source repository: https://github.com/fe2131-art/tos-webui-manager
Publisher: fe2131-art

## Package contents

The submitted package (`webui-manager-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `webui-manager-fe2131art.lang`, `webui-manager-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-webui-manager#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-webui-manager (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no telemetry and no update check. The server fetches favicons only from the service URLs you register (it downloads the page and /favicon.ico from your own services, up to 100 KB, and stores the icon as a data URI; no third-party favicon service is used). Optional health checks are off by default; when you enable them, the server polls only the health-check URLs you configure for your services. Optional SMTP alerts are off by default and send mail only to the SMTP server you configure. Stored service credentials and the SMTP password are encrypted at rest with Fernet (AES-128-CBC + HMAC-SHA256), keyed by APP_CREDENTIALS_KEY or SECRET_KEY. The catalog JSON export writes passwords in plaintext only if you tick 'include passwords'.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no telemetry and no update check. The server fetches favicons only from the service URLs you register (it downloads the page and /favicon.ico from your own services, up to 100 KB, and stores the icon as a data URI; no third-party favicon service is used). Optional health checks are off by default; when you enable them, the server polls only the health-check URLs you configure for your services. Optional SMTP alerts are off by default and send mail only to the SMTP server you configure. Stored service credentials and the SMTP password are encrypted at rest with Fernet (AES-128-CBC + HMAC-SHA256), keyed by APP_CREDENTIALS_KEY or SECRET_KEY. The catalog JSON export writes passwords in plaintext only if you tick 'include passwords'.
