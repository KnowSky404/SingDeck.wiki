# Getting started

[简体中文](Getting-Started-zh-CN) · [Home](Home)

Requires stable **sing-box 1.14.0+ / native Service API 4**. Keep your existing outbounds and rules. Do not publish your private configuration or API token.

## Automatic download and local hosting

In your existing `services` → `type: api` object, set `dashboard` to:

```json
{
  "enabled": true,
  "path": "./singdeck-dashboard",
  "download_url": "https://github.com/KnowSky404/SingDeck/releases/latest/download/singdeck.zip",
  "update_interval": "24h"
}
```

1. Use a new/empty directory writable by the user running sing-box. Relative paths use the core's working directory; an absolute path can be used instead.
2. Restart sing-box and wait for the download to finish. The core downloads/extracts the ZIP and serves it locally; visiting GitHub Pages is optional.
3. Open `http://127.0.0.1:<api-port>/dashboard/`. The root URL normally redirects to `/dashboard/`.
4. The entry form infers the API origin. Enter the API service's `secret` as the Bearer token, then connect. A manual endpoint must omit `/dashboard/`.

[Complete example](https://github.com/KnowSky404/SingDeck/blob/main/examples/sing-box-dashboard-download.json) · [Official dashboard fields](https://sing-box.sagernet.org/configuration/service/api/#dashboard)

`latest/download/singdeck.zip` follows stable releases, checked at `update_interval`. To pin a version, use a versioned asset, for example:

```text
https://github.com/KnowSky404/SingDeck/releases/download/v0.3.0/singdeck-v0.3.0.zip
```

A populated user-provided directory without the core's `.etag` marker is served as-is, without automatic updates. Switching a managed directory's download URL may still wait until its next scheduled update. Use a fresh directory when migrating; keep existing files as a backup rather than deleting them or forging `.etag`.

## Manual or offline installation

Download the ZIP and `SHA256SUMS` from [the same release](https://github.com/KnowSky404/SingDeck/releases/latest), verify its checksum, and extract the contents into `dashboard.path`. `index.html` and `assets/` must be directly inside that directory. GitHub's **Source code** archives are not compiled dashboards.

Release assets are `singdeck-v<version>.zip`, the stable filename `singdeck.zip`, and `SHA256SUMS`. Manually installed files are not core-managed auto-updates.

## Independent hosting and remote instances

Host the ZIP contents on a static HTTPS site, then connect from the entry form. Configure the API's exact CORS origin (scheme, host and port, without a path). Remote APIs require trusted HTTPS; loopback HTTP can be used through an SSH tunnel. Keep management listeners private and authenticated.

[Detailed deployment guide](https://github.com/KnowSky404/SingDeck/blob/main/docs/deployment.md) · [Troubleshooting](Troubleshooting)
