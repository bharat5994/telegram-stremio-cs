# Telegram-Stremio for CloudStream & Nuvio

A native CloudStream `.cs3` plugin that brings a self-hosted
[Telegram-Stremio](https://github.com/weebzone/Telegram-Stremio) server into
**CloudStream** and **Nuvio Enhanced**.

The plugin is a thin client: it talks to your Telegram-Stremio server through
its Stremio addon HTTP API (`/manifest.json`, `/catalog`, `/meta`, `/stream`,
`/subtitles`). Telegram access, indexing, file storage and streaming all stay
on your server.

## Requirements

- A running Telegram-Stremio server
- Your addon manifest URL:
  `https://your-server.example/stremio/YOUR_TOKEN/manifest.json`
- **CloudStream**, or **Nuvio Enhanced Android "full" build**

> Nuvio's iOS and Play Store builds cannot run `.cs3` DEX plugins. Only the
> Android "full" builds include the CloudStream runtime.

## Install

### CloudStream

1. **Settings → Extensions → Add repository**
2. Paste this repository URL:

   ```
   https://raw.githubusercontent.com/bharat5994/telegram-stremio-cs/main/repo.json
   ```

3. Install **TelegramStremio**
4. Open the plugin settings (gear icon) and either
   - paste the full manifest URL, or
   - enter the server URL and token separately

### Nuvio Enhanced (Android full build)

1. **Settings → Plugins → Add repository**
2. Paste the same repository URL
3. Install **TelegramStremio**
4. Nuvio has no CloudStream plugin settings screen, so configure it through
   search:

   ```
   tgs setup https://your-server.example/stremio/YOUR_TOKEN/manifest.json
   ```

   You can also paste the manifest URL directly into the search box. The first
   result confirms `Connected: ...`.

## Features

- Home catalogs from your server manifest (Recently Added, Popular, ...)
- Search across your Telegram library
- Movie and series details, including episodes
- Streams, with non-playable notice/donation entries filtered out
- Subtitles from your server
- IMDb-based loading, so Nuvio can use this plugin as a stream source for
  titles opened from its own catalogs

## Repository contents

| File | Purpose |
| --- | --- |
| `repo.json` | Repository manifest — the URL you add to the app |
| `plugins.json` | Plugin list with download URL, size and SHA-256 |
| `TelegramStremio.cs3` | The plugin package |
| `icon.png` | Repository and plugin icon |

## Updating

The plugin is built from the `cloudstream/` folder of
[weebzone/Telegram-Stremio](https://github.com/weebzone/Telegram-Stremio).

To publish a new build, replace `TelegramStremio.cs3`, update `fileSize` and
`fileHash` in `plugins.json`, and commit both files. The hash format is
`sha256-<64 lowercase hex characters>`.

## Troubleshooting

- **Repository rejected** — make sure you added the `repo.json` URL, not
  `plugins.json` or the `.cs3` file.
- **Plugin installs but no catalogs** — open the plugin settings and check the
  manifest URL; the home page must be refreshed after saving.
- **Nuvio cannot find the plugin** — confirm you are on an Android "full"
  build.
- **404 on the raw URL** — the branch must be `main` and the file names must
  match exactly (case-sensitive).

## Credits

- [weebzone/Telegram-Stremio](https://github.com/weebzone/Telegram-Stremio) — the server this plugin talks to
- [recloudstream/cloudstream](https://github.com/recloudstream/cloudstream) — the plugin platform

This repository only hosts the compiled plugin. It is not affiliated with
Telegram, CloudStream or Nuvio.
