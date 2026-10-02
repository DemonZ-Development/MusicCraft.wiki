# CurseForge (Paper / Spigot / Bukkit Plugin)

The Music Craft server plugin coordinates synchronized jukebox states, shared queues, player permissions, radio streams, and local MP3 relays.

- Platform: CurseForge (Bukkit Plugins)
- Author: DemonZDevelopment
- Game Version: Paper / Spigot / Bukkit 26.3
- File: `MusicCraft-Paper-1.0.0.jar`
- Companion Mod: [CurseForge Fabric Mod](CurseForge-Fabric)

---

### Plugin Features

- Synced Playback: When a player starts a track or adjusts the queue at a jukebox, all nearby players hear the same audio simultaneously.
- Server MP3 Streaming: Drop audio files in `plugins/MusicCraft/music/`. They stream to clients over Minecraft packets without opening extra ports.
- Regional Radio: Discovers online radio streams based on server location, or custom country codes defined in `config.yml`.
- Vanilla Compatibility: Unmodded vanilla clients can join and play normally without errors.

---

### Setup

1. Place `MusicCraft-Paper-1.0.0.jar` into your server `plugins/` directory.
2. Start the server to generate `plugins/MusicCraft/config.yml`.
3. Set your preferred `server-id` (for example `server-id: survival-1`).
4. Run `/musiccraft admin reload` to apply settings.
5. Players install the companion [Fabric Mod](CurseForge-Fabric) to open the player GUI and hear audio.
