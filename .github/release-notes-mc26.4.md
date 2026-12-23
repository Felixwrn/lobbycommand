LobbyCommand 1.0 updated for Minecraft 26.4 and Java 25.

Requires Spigot 26.4 or a compatible Paper 26.4 server and Java 25. The proxy
must support BungeeCord plugin messaging and have the lobby destination
configured. Copy `LobbyCommand-1.0.jar` into the server's `plugins/` directory,
restart the server, and set `server` and `message` in
`plugins/LobbyCommand/config.yml`. Players need the `lobby.use` permission.

Servers older than 26.4, such as 26.3, refuse to load this build. Keep using the
`mc26.3` release there.

The JAR is built from this release tag with `mvn -B -ntp clean verify`.
`SHA256SUMS` contains its SHA-256 checksum. Compilation and the Maven verification
lifecycle passed; an in-game server test was not performed.
