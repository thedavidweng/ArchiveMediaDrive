# ArchiveMediaDrive

[![CI](https://github.com/thedavidweng/ArchiveMediaDrive/actions/workflows/ci.yml/badge.svg)](https://github.com/thedavidweng/ArchiveMediaDrive/actions/workflows/ci.yml)

**Use Internet Archive as a native media source inside Kodi, Jellyfin, and Emby.**

ArchiveMediaDrive turns Internet Archive items, Collections, Favorites, and saved searches into provider-style folders inside media applications. Users install the adapter for the media server or player they already run, add an Internet Archive source, and browse the result from that application's normal interface.

ArchiveMediaDrive has no required standalone server, public port, WebDAV deployment, reverse proxy, or separate service account.

## What the project does

A configured source becomes a stable tree:

```text
Internet Archive
├── My Favorites
│   ├── item-identifier-a
│   │   └── files exposed by the Internet Archive item
│   └── item-identifier-b
│       └── files exposed by the Internet Archive item
└── Prelinger Collection
    └── item-identifier-c
        └── files exposed by the Internet Archive item
```

ArchiveMediaDrive preserves Internet Archive identifiers, filenames, directories, and available files. The host application remains responsible for playback, format support, subtitle handling, metadata presentation, transcoding, and watch state.

## Native integrations

### Kodi

`plugin.video.archivemediadrive` is a pure Python video/audio source. It appears inside Kodi's normal add-on browser, presents Internet Archive sources as folders, and resolves selected files to Archive.org URLs for Kodi's player.

The Kodi adapter uses the official `internetarchive` Python library. It does not bundle rclone because Kodi's official Python add-on repository rejects compiled binaries. A release build vendors the source form of the required Python packages.

### Jellyfin

The Jellyfin server plugin provides two modes:

- **Channel mode:** the default. Sources appear as a native remote-content channel. The plugin lists item files and returns direct media URLs. It requires no FUSE mount and no persistent helper process.
- **Managed Library mode:** optional. The plugin downloads a pinned official rclone build, verifies its checksum, starts `rclone mount` as a child of Jellyfin, registers the mounted root as a normal library path, and stops the mount with the server. This mode is intended for standard-library behavior and clients such as Infuse that may not expose Jellyfin Channels.

### Emby

The Emby server plugin follows the same model:

- native Channel mode for zero-setup browsing;
- optional plugin-managed rclone mount for a standard Emby library.

The user installs one plugin and configures sources in the Emby dashboard. ArchiveMediaDrive does not run as an independently deployed service.

### Plex

Modern Plex does not provide a supported content-provider plugin path. Plex removed plugin-based content playback and continues to retire the legacy plug-in framework. ArchiveMediaDrive therefore ships no Plex provider. Generic filesystem mounting remains outside the Plex plugin deliverable because it cannot offer the requested native installation model.

## Installation model

Published packages install through each host's native extension workflow. Step-by-step guides live under [`docs/how-to/`](docs/how-to):

- [Kodi guide](docs/how-to/kodi.md)
- [Jellyfin guide](docs/how-to/jellyfin.md)
- [Emby guide](docs/how-to/emby.md)

### Kodi

1. Install the ArchiveMediaDrive repository ZIP.
2. Open **Add-ons → Install from repository → ArchiveMediaDrive → Video add-ons**.
3. Install **ArchiveMediaDrive**.
4. Open the add-on settings and add an item, Collection, Favorites user, or search source.

Development packaging:

```bash
python plugins/kodi/build_vendor.py
python plugins/kodi/package_release.py
```

`build_vendor.py` vendors the pure-Python dependencies. `package_release.py` builds a Kodi add-on ZIP, a repository add-on ZIP, `addons.xml`, and checksums under `plugins/kodi/repo/`.

### Jellyfin

1. Add the ArchiveMediaDrive plugin-repository manifest in the Jellyfin dashboard.
2. Install **ArchiveMediaDrive** from the Catalog and restart Jellyfin.
3. Configure sources under the plugin page.
4. Use Channel mode by default. Enable Managed Library mode only when a standard Jellyfin library is required.

The plugin downloads and verifies its pinned official rclone runtime automatically. Managed Library mode performs prerequisite checks for FUSE or WinFsp.

### Emby

1. Install the ArchiveMediaDrive beta package or Catalog entry.
2. Restart Emby and open the plugin configuration page.
3. Add sources and use Channel mode.
4. Enable Managed Library mode only for standard-library clients.

### Development checks

```bash
make verify-tree
make test
```

The server adapters use .NET SDK 10.0. Jellyfin targets Server/API 12.3.0 and .NET 10; Emby compiles against `MediaBrowser.Server.Core` 4.9.1.90 and is tested against Server 4.9.3.0 plus 4.10.0.11-beta.

Release ZIPs for Jellyfin and Emby include the plugin DLL, the shared Core DLL, and the pinned rclone runtime manifest. The Kodi release ZIP is produced by `package_release.py` and includes vendored pure-Python dependencies.

## Source types

Each adapter supports the same source contract:

```json
{
  "id": "my-favorites",
  "name": "My Favorites",
  "kind": "favorites",
  "value": "archive-org-username",
  "refreshMinutes": 360
}
```

Supported `kind` values:

- `item`: one item URL or identifier;
- `collection`: one Collection URL or identifier;
- `favorites`: one public Archive.org username or `fav-*` identifier;
- `search`: one Internet Archive search expression.

## What ArchiveMediaDrive deliberately does not do

- choose a preferred MKV, MP4, audio file, subtitle, or derivative;
- rename files or reorganize seasons and episodes;
- scrape TMDb, MusicBrainz, or other metadata providers;
- download or match subtitles;
- transcode, remux, or proxy media through an ArchiveMediaDrive server;
- maintain a separate user-facing media database;
- replace the host application's playback or watch-state systems.

Adapters may declare a file's basic audio/video type when a host API requires it. That declaration uses the Internet Archive file metadata and filename only; it is not a preferred-file selection layer.

## Upstream foundations

ArchiveMediaDrive builds on existing projects:

- the official Internet Archive `internetarchive` Python library and `ia` CLI for source and item behavior;
- rclone's Internet Archive backend for item file access, Range reads, and public links;
- rclone mount for optional standard-library projection;
- Kodi's Python plugin-source API;
- Jellyfin and Emby Channel and server-plugin APIs.

The .NET adapters use the public Internet Archive search API for source resolution because Jellyfin and Emby do not ship a Python runtime. Their behavior is contract-tested against fixtures produced by the official `ia` client.

## Repository layout

```text
plugins/
├── kodi/       pure Python Kodi provider
├── jellyfin/   Jellyfin Channel + managed-library plugin
├── emby/       Emby Channel + managed-library plugin
└── plex/       documented platform limitation

shared/
├── dotnet/     source resolution and rclone orchestration shared by server plugins
└── contracts/  source and raw-node contracts

runtime/
└── rclone/     pinned runtime manifest and bootstrap rules

tools/
└── reference-cli/  development harness; not an end-user deployment
```

## Current status

The repository is now an implementation. It includes:

- shared source and runtime contracts;
- Kodi add-on with source editor, cache, and repository packaging;
- Jellyfin Channel and Managed Library plugin;
- Emby Channel and Managed Library plugin;
- pinned rclone bootstrap with checksum verification;
- CI, security, release, and lint workflows;
- unit and contract tests for .NET and Python.

The reference CLI under `tools/reference-cli` remains a development harness for fixtures and debugging.

## Security model

- rclone Remote Control is never exposed over a TCP listener in normal operation.
- Channel mode invokes `rclone rc --loopback` as a short-lived subprocess.
- Managed Library mode starts one plugin-owned `rclone mount` child process.
- rclone downloads are pinned and SHA-256 verified.
- source refresh is read-only and media bytes flow directly from Archive.org to the host player or rclone mount.
- credentials remain in the host plugin's private configuration directory.

## Distribution targets

- Kodi: ArchiveMediaDrive add-on repository first, then submission to Kodi's official repository after source-only packaging and policy review.
- Jellyfin: ArchiveMediaDrive plugin repository manifest plus GitHub Release ZIPs.
- Emby: beta DLL/ZIP releases followed by Emby Catalog submission.
- Plex: no provider package until Plex exposes a supported content-source extension API.

## Documentation

Documentation follows the [Diátaxis](https://diataxis.fr/) structure: tutorials for learning, how-to guides for tasks, reference for lookup, explanation for understanding.

Tutorials — learn by doing:

- [Your first virtual drive](docs/tutorials/first-virtual-drive.md) — turn one Archive.org item into a browsable tree with the reference CLI.

How-to guides — solve a task:

- [Kodi](docs/how-to/kodi.md) — install, add Sources, browse and play;
- [Jellyfin](docs/how-to/jellyfin.md) — install, Channel mode, Managed Library mode;
- [Emby](docs/how-to/emby.md) — install, Channel mode, Managed Library mode;
- [Verify a Source](docs/how-to/verify-a-source.md) — check an Identifier, Collection, Favorites owner, or search expression before adding it to a host;
- [Run the development checks](docs/how-to/development-checks.md) — verify-tree, test suites, and Kodi packaging locally.

Reference — look it up:

- [Sources](docs/reference/sources.md) — kinds, fields, limits, and examples;
- [Reference CLI (`amd`)](docs/reference/reference-cli.md) — commands, state files, config format, exit codes.

Explanation — understand the design:

- [Architecture](docs/ARCHITECTURE.md) — runtime boundaries and ownership;
- [Platform support](docs/PLATFORM_SUPPORT.md) — supported hosts and constraints;
- [Operations](docs/OPERATIONS.md) — where state lives and how lifecycle works;
- [Plugin distribution](docs/PLUGIN_DISTRIBUTION.md) — release artifacts and versioning;
- [Test matrix](docs/TEST_MATRIX.md) — what is tested on which hosts;
- [Threat model](docs/threat-model.md) — security assumptions and surfaces;
- [Architecture decisions](docs/adr) — durable decisions behind the design;
- [Glossary](GLOSSARY.md) — project terms and the words to avoid.

Command output blocks in these documents were captured from real runs (macOS, Python 3.14, rclone 1.71.1, `ia` 5.9.0 unless a block says otherwise). Blocks that are illustrative rather than captured are labeled as such.

## License

ArchiveMediaDrive is licensed under AGPL-3.0-or-later. rclone is MIT-licensed. The Internet Archive Python client is AGPL-3.0.
