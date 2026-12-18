**Deutsch** | [English](README.md)

# Unraid-Vorlagen

Docker-Vorlagen für Unraid Community Applications.

| App | Was sie macht | Vorlage |
|---|---|---|
| [wavehouse](https://github.com/niclas3332/wavehouse) | Deine eigene Musik-Streaming-App: die Songs deiner Playlists als Dateien auf deinem Server, abgespielt im Browser oder als App auf dem Handy, auch offline. | [`templates/wavehouse.xml`](templates/wavehouse.xml) |
| [KanuTime](https://github.com/niclas3332/kanutime) | Selbst gehostete Coding-Statistik für die WakaTime-Plugins (ein wakapi-Fork): Dashboard mit Vergleichen, Sessions, Kalender, Ziele, KI-Kosten, GitHub-Commits neben der Coding-Zeit, teilbare Karten. Deutsch und Englisch. | [`templates/kanutime.xml`](templates/kanutime.xml) |
| [nginx-proxy-manager-extended](https://github.com/niclas3332/nginx-proxy-manager-extended) | Reverse-Proxy-Manager mit nginx, Let's Encrypt, Zugriffsstatistiken, MCP-Server und NPM-Import. | [`templates/nginx-proxy-manager-extended.xml`](templates/nginx-proxy-manager-extended.xml) |
| [YourSpotify-extended](https://github.com/niclas3332/YourSpotify-extended) | Selbst gehostete Spotify-Statistiken mit MCP-Server, damit Claude oder ChatGPT deinen Hörverlauf lesen und Spotify steuern können. | [`templates/yourspotify-extended.xml`](templates/yourspotify-extended.xml) |

## Installieren

In Unraid **Apps** öffnen und nach der App suchen. Ohne Community Applications: die XML-Datei nach
`/boot/config/plugins/dockerMan/templates-user/my-<app>.xml` kopieren, dann **Docker → Add Container** und die Vorlage wählen.

Die Einrichtung jeder App (Datenbank, URLs, Geheimnisse) steht in ihrem README.

## Pflege

Dieses Repo folgt dem Aufbau des [Community-Apps-Starters](https://github.com/unraid/unraid-community-apps-starter):

- `ca_profile.xml` und `icon.svg` bleiben im Hauptordner.
- Eine XML-Datei pro Docker-App unter `templates/`. Jede App braucht ein `<Repository>`-Tag.
- Jede `TemplateURL` zeigt auf die Raw-GitHub-URL ihrer eigenen XML-Datei.
- Nach einer Änderung auf [ca.unraid.net/submit](https://ca.unraid.net/submit) **Validate** und **Scan** ausführen.

## Hilfe

Fehler und Fragen bitte als GitHub-Issue bei der jeweiligen App melden.
