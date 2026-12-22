# Jellyfin for Pockets

Stream your movies, TV shows, and music from a self-hosted Jellyfin server with [Pockets](https://github.com/runpockets/pockets). This Compose Pocket uses the official Jellyfin 12.4 container image on ARM64 and AMD64.

## Pocket and server versions

The Pocket has its own release number so packaging fixes can ship independently of Jellyfin. Pocket v1.0.0 runs Jellyfin 12.4. If you previously saw 12.4 as the Pocket version, the change to 1.0.0 leaves the server image and your library configuration unchanged.

## Set up Jellyfin

1. In a version of Pockets that supports Compose Pockets, choose **New pocket → GitHub** and enter this repository's URL. Choose **Build & start**.
2. Open **Jellyfin → Manage → Storage & Permissions**. In the **media** row, choose the folder that holds your library. For a NAS, mount the share on the computer running Pockets before choosing the folder.
3. Stop and start the Pocket to apply the folder grant. Jellyfin sees the folder at `/media` and can read files there as UID and GID `1000`.
4. Open Jellyfin and complete the setup wizard. Choose a server name and administrator credentials. Add a library and select `/media` or a subfolder such as `/media/Movies`.

To watch on another device, turn on **Share on your tailnet** under the Pocket's **Tailscale** settings. Connect the other device to the same Tailscale network and open the QR code URL in a browser or enter the direct HTTPS URL in the Jellyfin app. [Jellyfin clients](https://jellyfin.org/downloads/clients/)

## Storage and memory

- Pockets backs up Jellyfin's configuration and database from `/config`.
- The `/cache` volume holds temporary files and transcodes. Pockets excludes it from backups.
- Pockets mounts the chosen media folder read-only. Keep network shares connected while Jellyfin is scanning or playing media.
- The container has a 1.5 GiB memory limit. If indexing or transcoding runs out of memory, increase `mem_limit` in `compose.yaml` and make sure the container runtime has sufficient RAM. [Jellyfin hardware guide](https://jellyfin.org/docs/general/administration/hardware-selection/#system-memory-ram)

## License

This Pocket's configuration and documentation are licensed under the [Apache License 2.0](LICENSE). Jellyfin is maintained and licensed by the [upstream Jellyfin project](https://github.com/jellyfin/jellyfin).
