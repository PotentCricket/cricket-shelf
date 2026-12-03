# Cricket Shelf

An independent community app store for umbrelOS. It includes [Mediarium](https://mediarium.app/) 4.1.3 and [HolyArrs](https://holyarrs.com/) 1.3.18.
Both container images are pinned to multi-platform digests for Linux amd64 and arm64.

Add the store's Git repository URL in **App Store → ⋯ → Community App Stores**.
Open the Cricket Shelf App Store, install Mediarium, and launch it to complete
Mediarium's first-run wizard.

Umbrel stores Mediarium's configuration and media in the app's persistent
directory. Downloads and library folders share one mount so Mediarium can
hardlink files. The app uses Umbrel's authenticated web proxy. The optional
inbound torrent peer port is not published.

For HolyArrs, create an owner account on first launch. The local media mount
is `/data`. For NZB downloads, connect SABnzbd or NZBGet and grant HolyArrs
access to the completed downloads folder in Umbrel's app settings so it can
import the files.
