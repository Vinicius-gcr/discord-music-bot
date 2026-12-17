# 0800 Beats

Music bot for Discord, written in Python. It plays tracks from YouTube by link or search and from Spotify links, with a queue, history and button controls.

The point of the project is to be a free option instead of paid music bots. It runs on hardware you control and only uses open libraries.

## Features

- YouTube playback by link or search.
- Spotify links for tracks, albums and playlists.
- Queue and play history.
- Pause, resume, skip and go back.
- Loop the current track.
- Volume from 0% to 150%.
- Start a track at a given timestamp.
- Progress bar with elapsed and total time.
- Buttons to control playback inside Discord.
- Prefix commands (`!command`) and slash commands (`/command`).
- One queue per server.

## Commands

| Command | What it does |
|---|---|
| `!play` | Play a track or add it to the queue |
| `!pausar` / `!pause` | Pause |
| `!retomar` / `!resume` | Resume |
| `!avancar` / `!skip` | Next track |
| `!voltar` / `!back` | Previous track |
| `!loop` | Toggle loop |
| `!volume` | Set volume, 0 to 150 |
| `!np` | Show the current track and progress |
| `!parar` / `!stop` | Stop and disconnect |

Every command also works with `/`. Aliases are in the code next to each handler.

## Requirements

- Python 3.10 or newer
- [FFmpeg](https://ffmpeg.org/download.html) installed and on your `PATH`

## Running it

Create a bot in the [Discord Developer Portal](https://discord.com/developers/applications) and copy its token.

```bash
git clone https://github.com/Vinicius-gcr/discord-music-bot.git
cd discord-music-bot
pip install -r requirements.txt
```

Environment variables:

| Variable | Required | Description |
|---|---|---|
| `DISCORD_TOKEN` | Yes | Bot token |
| `SPOTIFY_CLIENT_ID` | No | Spotify app ID, needed for the official API |
| `SPOTIFY_CLIENT_SECRET` | No | Spotify app secret |

Linux and macOS:

```bash
export DISCORD_TOKEN="your_token"
python main.py
```

Windows PowerShell:

```powershell
$env:DISCORD_TOKEN="your_token"
python main.py
```

## Spotify

The Spotify API is optional. Without credentials the bot reads track data from Spotify's public oEmbed endpoint.

## Files

```
main.py            # commands, player, queue and Spotify handling
requirements.txt   # dependencies
```
