# Changelog

All notable changes to this project are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/). The build script copies the section for the version it builds into the package, where Package Center shows it as "What's new".

## [1.0.3] - 2026-12-23

Fixes opening the admin UI on newer DSM updates.

### Fixed

- The admin UI opens again on DSM 7.4.1 Update 1 and later. There the package can't fetch DSM's SynoToken itself, so vTuner Radio said it "couldn't confirm your DSM login" to a signed-in administrator (issue #4). The page now fetches the token in your browser and sends it with every request.

### Changed

- When the login check refuses the page, the reason and the details to report are shown in the page.
- Export downloads the list through the page, so the request carries the DSM token in a header, not in the address.

## [1.0.2] - 2026-12-23

Maintenance release. The app works as before.

### Security

- Built with Go 1.27.5, which fixes 7 problems in Go's standard library that 1.0.1 was built with (Go 1.27.3). Most of them let a client on the network crash or slow down the server with a malformed request.

### Changed

- Releases are built with the newest Go patch release and are checked for known vulnerabilities before they are published. A weekly check also runs on the code and on the latest release.
- The Docker test environment uses nginx 1.30 and Alpine 3.24, and Dependabot keeps them up to date.
- The specifications of the changes released in 1.0.0 are merged into `openspec/specs`.

## [1.0.1] - 2026-11-09

Security fixes from a review of what a malicious station list or directory entry could do. None of them allowed control of the NAS.

### Changed

- The relay plays stations you added (or imported) only from servers on the internet. To relay a station from a server on your home network, set `VTUNER_RELAY_LAN=true` in `settings.env`. Stations from the public directory always stay on the internet.
- The relay never connects to the NAS's own network addresses, not only its loopback address.
- A relayed answer is always sent as audio, never as a web page.
- One receiver address can play at most 2 relayed streams at a time, so one device can't take every relay slot.
- The public directory cache is limited to 64 MB, and one directory answer to 8 MB.
- The receiver address is taken from the last `X-Forwarded-For` entry, which the reverse proxy adds, so a client can't pretend to be another receiver.

## [1.0.0] - 2026-11-06

First public release.

### Added

- Synology package for DSM 7 that answers a receiver's vTuner requests from the NAS, tested with a Denon RCD-N7 on a DS220+ with DSM 7.4.
- A station list per receiver, with folders, sub-folders and your own stations.
- Browsing the public radio-browser.info directory by country and genre on the receiver.
- Virtual folders that fill themselves from the directory by country, up to 10 genres, language, format, minimum bitrate or name, with a sort order, a maximum size and a preview.
- Playing HTTPS stations through the NAS for the receiver.
- An admin UI in the DSM main menu, for DSM administrators only, with import and export, a URL test, receiver requests and a log.
- Automatic upgrades of the stored data after a package update, with a copy of the old data kept in the `backups` folder.
- A Docker test environment and a test receiver, so that you can try it without a NAS.
