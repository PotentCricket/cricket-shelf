# Cricket Shelf

This Umbrel community store packages [Mediarium](https://mediarium.app/) 4.1.3.
The container image is pinned to a multi-platform digest for Linux amd64 and arm64.

Add the store's Git repository URL in **App Store → ⋯ → Community App Stores**.
Open the Cricket Shelf App Store, install Mediarium, and launch it to complete
Mediarium's first-run wizard.

Umbrel stores Mediarium's configuration and media in the app's persistent
directory. Downloads and library folders share one mount so Mediarium can
hardlink files. The app uses Umbrel's authenticated web proxy. The optional
inbound torrent peer port is not published.
