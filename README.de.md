**Deutsch** | [English](README.md)

# Unraid-Vorlagen

Docker-Vorlagen für Unraid Community Applications.

| App | Was sie macht | Vorlage |
|---|---|---|
| [wavehouse](https://github.com/niclas3332/wavehouse) | Deine eigene Musik-Streaming-App: die Songs deiner Playlists als Dateien auf deinem Server, abgespielt im Browser oder als App auf dem Handy, auch offline. | [`templates/wavehouse.xml`](templates/wavehouse.xml) |
| [YourSpotify-MCP](https://github.com/niclas3332/yourspotify-mcp) | Selbst gehostete Spotify-Statistiken mit MCP-Server, damit Claude oder ChatGPT deinen Hörverlauf lesen und Spotify steuern können. | [`templates/yourspotify-mcp.xml`](templates/yourspotify-mcp.xml) |

## Installieren

In Unraid **Apps** öffnen und nach der App suchen. Ohne Community Applications: die XML-Datei nach
`/boot/config/plugins/dockerMan/templates-user/my-<app>.xml` kopieren, dann **Docker → Add Container** und die Vorlage wählen.

Die Einrichtung jeder App (Datenbank, URLs, Geheimnisse) steht in ihrem README.

## Hilfe

Fehler und Fragen bitte als GitHub-Issue bei der jeweiligen App melden.
