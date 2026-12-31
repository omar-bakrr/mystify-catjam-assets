# Mystify Cat Jam Assets 🐱🎵

Video files for **Cat Jam Synced**, a [Mystify](https://github.com/Angelydapeely56/Mystify) extension that shows a jamming cat in place of the album cover, at a speed close to the song's tempo.

## Why this repo exists

Mystify extensions can't play WebM or change a video's playback speed. So the cat is pre-rendered as H.264 MP4 files, one for each tempo step.

| Files | Tempo range | Step | Count |
|---|---|---|---|
| `catjam/catjam_{bpm}.mp4` | 70–180 BPM | 5 BPM | 23 |

Each video is 384×384, 20 fps and at most 9 seconds long.

## Setup

1. In Mystify, open **Settings → Extensions → Add extension** and choose `cat-dancing.js`.
2. Turn it on.
3. Turn off **Animated Covers** if you use it, because both use the cover video.

The video URL is already set, so there is nothing to paste.

## Settings

| Setting | What it does |
|---|---|
| Enable Cat Jam | Shows or hides the cat. |
| Custom Cat Video URL (.mp4) | Uses your own videos. `{bpm}` is replaced by the tempo step. |
| Default BPM | Used when the track tempo is unavailable. |
| Adjust BPM using danceability & energy | Disabled. Mystify gives extensions the tempo only. |

## Limitations

- The speed follows the tempo, but head bobs may not land exactly on the beat.
- An internet connection is needed to load the videos.
- The background is a solid dark color.
