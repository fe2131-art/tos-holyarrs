# holyarrs for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for holyarrs 1.4.3,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/HolyArrs/HolyArrs
Help / documentation: https://docs.holyarrs.com/start/first-run/
Source repository: https://github.com/fe2131-art/tos-holyarrs
Publisher: fe2131-art

## Package contents

The submitted package (`holyarrs-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `holyarrs-fe2131art.lang`, `holyarrs-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-holyarrs#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-holyarrs (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: by default, title metadata (names, dates, posters, scores) is looked up through the HolyArrs metadata server at api.holyarrs.com: each lookup sends only the search words or TMDB/MusicBrainz ids, the display language and region, an install token (not a person) and the public IP for a country count; files, folder paths, library contents, users and keys never leave the NAS, and there is no telemetry apart from the country count (turn it off with 'Count this install' in Settings, or use your own TMDB key so TMDB is asked directly). The daily update check is off in this package (HOLYARRS_UPDATE_CHECK=off), so no update request is sent. Indexers (Torznab/Newznab, Prowlarr, Jackett), downloaders (qBittorrent, Transmission, Deluge, rTorrent, aria2, SABnzbd, NZBGet) and media servers (Plex, Jellyfin, Emby) are contacted only if you configure them; while a download is active, seeder counts are checked against the public trackers named in the torrent (info hash only). At start it also fetches the plugin list and download counts from plugins.holyarrs.com (no account, library or key data is sent; if unreachable, plugin website listings stay stopped). This package is not affiliated with or endorsed by the HolyArrs project (HolyArrs).

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: by default, title metadata (names, dates, posters, scores) is looked up through the HolyArrs metadata server at api.holyarrs.com: each lookup sends only the search words or TMDB/MusicBrainz ids, the display language and region, an install token (not a person) and the public IP for a country count; files, folder paths, library contents, users and keys never leave the NAS, and there is no telemetry apart from the country count (turn it off with 'Count this install' in Settings, or use your own TMDB key so TMDB is asked directly). The daily update check is off in this package (HOLYARRS_UPDATE_CHECK=off), so no update request is sent. Indexers (Torznab/Newznab, Prowlarr, Jackett), downloaders (qBittorrent, Transmission, Deluge, rTorrent, aria2, SABnzbd, NZBGet) and media servers (Plex, Jellyfin, Emby) are contacted only if you configure them; while a download is active, seeder counts are checked against the public trackers named in the torrent (info hash only). At start it also fetches the plugin list and download counts from plugins.holyarrs.com (no account, library or key data is sent; if unreachable, plugin website listings stay stopped). This package is not affiliated with or endorsed by the HolyArrs project (HolyArrs).
