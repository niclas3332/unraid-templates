[Deutsch](README.de.md) | **English**

# Unraid templates

Docker templates for Unraid Community Applications.

| App | What it does | Template |
|---|---|---|
| [wavehouse](https://github.com/niclas3332/wavehouse) | Your own music streaming app: the songs of your playlists as files on your server, played in the browser or as an app on your phone, also offline. | [`templates/wavehouse.xml`](templates/wavehouse.xml) |
| [KanuTime](https://github.com/niclas3332/kanutime) | Self-hosted coding statistics for the WakaTime plugins (a wakapi fork): dashboard with comparisons, sessions, calendar, goals, AI coding costs, GitHub commits next to your coding time, shareable cards. English and German. | [`templates/kanutime.xml`](templates/kanutime.xml) |
| [nginx-proxy-manager-extended](https://github.com/niclas3332/nginx-proxy-manager-extended) | Reverse proxy manager with nginx, Let's Encrypt, request analytics, an MCP server and an NPM importer. | [`templates/nginx-proxy-manager-extended.xml`](templates/nginx-proxy-manager-extended.xml) |
| [YourSpotify-extended](https://github.com/niclas3332/YourSpotify-extended) | Self-hosted Spotify statistics with an MCP server, so Claude or ChatGPT can read your listening history and control Spotify. | [`templates/yourspotify-extended.xml`](templates/yourspotify-extended.xml) |

## Install

In Unraid, open **Apps** and search for the app. Without Community Applications: copy the XML file to
`/boot/config/plugins/dockerMan/templates-user/my-<app>.xml`, then **Docker → Add Container** and pick the template.

The setup of each app (database, URLs, secrets) is described in its README.

## Maintaining

This repository follows the layout of the [Community Apps starter](https://github.com/unraid/unraid-community-apps-starter):

- `ca_profile.xml` and `icon.svg` stay in the repository root.
- One XML file per Docker app under `templates/`. Every app needs a `<Repository>` tag.
- Each `TemplateURL` points at the raw GitHub URL of its own XML file.
- After a change, run **Validate** and **Scan** at [ca.unraid.net/submit](https://ca.unraid.net/submit).

## Support

Bug reports and questions go to the GitHub issues of the app.
