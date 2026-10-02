# Modrinth

Music Craft is published on Modrinth by DemonZDevelopment.

- Project Page: [https://modrinth.com/project/q6QLXW2i](https://modrinth.com/project/q6QLXW2i)

---

### Files

| Role | Artifact | Destination |
| --- | --- | --- |
| Client (Player) | `MusicCraft-Fabric-1.0.0.jar` + Fabric API | `.minecraft/mods/` |
| Server (Host) | `MusicCraft-Paper-1.0.0.jar` | Server `plugins/` |

---

### Client Requirements (Fabric)

- Minecraft Java 26.3
- Java 25
- Fabric Loader 0.19.5 or newer
- [Fabric API](https://modrinth.com/mod/fabric-api) for 26.3

After installing, connect to a Paper server running the plugin, walk up to a jukebox, and right-click it with an empty hand.

---

### Server Requirements (Paper / Spigot / Bukkit)

- Paper, Purpur, Spigot, or CraftBukkit on Minecraft 26.3 with Java 25
- Place `MusicCraft-Paper-1.0.0.jar` into `plugins/` and start the server.
- Set a unique `server-id` in `plugins/MusicCraft/config.yml`. The default api-url handles public library requests.

---

### Update Checks

The Fabric mod and Paper plugin query Modrinth every 5 hours for newer releases targeting Minecraft 26.3. If a newer version is listed, operators and players see an update notification in chat once per session.
