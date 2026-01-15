# Custom Discs

The main feature of Mixer is "burning" audio from the web onto in-game music discs.

## 1. Burning a Disc

The main command is `/mixer burn`.

* **Command:** `/mixer burn <url>`
* **Permission:** `mixer.command.burn`
* **What it does:** This command takes the URL you provide and "burns" it onto the music disc you are currently holding in your main hand.

### Supported Sources

You can burn links from many sources:
* **YouTube** (if enabled in config)
* **SoundCloud**
* **Twitch** streams
* **Direct HTTP(S)** links to `.mp3` files
* **Cobalt Protocol:** Use `cobalt://<url>` to process links via Cobalt.tools (supports hundreds of sites without needing an API key).

## 2. Playing a Disc

Playing a custom disc is easy.

1.  Hold the custom disc you just burned.
2.  Either **Right-click** on a Jukebox or use a **Portable Speaker**.
3.  All players nearby with Simple Voice Chat will hear the music.