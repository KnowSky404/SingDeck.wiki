# Troubleshooting

[简体中文](Troubleshooting-zh-CN) · [Home](Home)

## Old dashboard after switching or updating

**Try Ctrl + Shift + R first** in Firefox on Windows/Linux. A confirmed migration case was resolved by this force reload: sing-box already served SingDeck, but the normal browser window still showed the previous dashboard. There was no need to reinstall files or change the entry route.

If the old page remains:

1. Try a new private window. If it shows SingDeck, investigate the normal browser's cache or a previous dashboard's Service Worker.
2. In Firefox, open `about:debugging#/runtime/this-firefox`. Under **Service Workers**, unregister a record for this dashboard's origin if one exists. Close all tabs for that origin, reopen the dashboard and force reload. Do not unregister unrelated applications. [Firefox documentation](https://firefox-source-docs.mozilla.org/devtools-user/about_colon_debugging/)
3. Compare the actual server response, replacing the example port with your API port:

   ```sh
   curl --noproxy '*' -fsS http://127.0.0.1:9090/dashboard/ | head -c 600
   ```

   A title containing **SingDeck** means this request received SingDeck HTML. If the browser still differs, check its cache, proxy or local forwarding path. In WSL setups, compare the response from Windows and WSL before assuming their requests reach the same listener.

A redirect from the API root `/` to `/dashboard/` is expected. It does not select or redirect to the official dashboard. The API endpoint entered in SingDeck is the origin, e.g. `http://127.0.0.1:9090`, without `/dashboard/`.

## Core still serves old files or does not download

- Check `dashboard.path`. An explicit absolute path is the resource directory; a relative/default path is resolved from the core's working directory. For the official systemd command using `-D /var/lib/sing-box`, an unset dashboard path normally resolves to `/var/lib/sing-box/dashboard`.
- Check the effective service command with `systemctl show sing-box.service -p ExecStart` and inspect core logs for dashboard download errors. Redact secrets before sharing output.
- A populated directory without `.etag` is treated as user-provided and is not auto-updated.
- A managed directory with a recent `.etag` may wait until `update_interval` expires, even after the configured download URL changes. This core-side scheduling is separate from browser caching.
- To migrate, configure a new writable directory and keep the old one as a backup. The running service user must be able to write the new directory. Do not fabricate `.etag` or delete private configurations.
- Confirm GitHub release assets are reachable from the core's network. If needed, configure `dashboard.http_client` using the [official HTTP client options](https://sing-box.sagernet.org/configuration/shared/http-client/).

## Connection and data questions

| Symptom | Check |
| --- | --- |
| Authentication failed | Enter the API service's current `secret`; tokens are not persisted |
| Connection interrupted | Endpoint, trusted TLS, exact CORS origin and browser local-network permission |
| Remote HTTP rejected | Use HTTPS or a loopback SSH tunnel; do not disable certificate checks |
| Reload asks for a token | Expected: refresh and disconnect clear memory-only credentials |
| INFO core config but DEBUG/TRACE available | The native API log stream can include more levels; the panel defaults to INFO-and-above filtering without changing the core |
| No Blocked connection filter | API 4 reports Active/Closed via close timestamps, without an independent Blocked flag |
| Some closed records disappear | The core and dashboard retain bounded history; reconnect resets from the server snapshot |
| Unsupported API | Verify stable core 1.14.0+ and API 4; other revisions need compatibility verification |

[Getting started](Getting-Started) · [Detailed deployment guide](https://github.com/KnowSky404/SingDeck/blob/main/docs/deployment.md)
