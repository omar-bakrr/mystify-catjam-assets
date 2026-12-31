📖 Overview

Because Mystify renders natively via Rust and wgpu without a browser DOM or WebM support, this repository hosts 23 pre-rendered MP4 variants of the classic vibing cat animation at different playback speeds. The extension automatically selects and plays the clip closest to your current track's tempo.

🔗 URL Template

Paste this template into the Video URL field inside Mystify (Settings → Extensions → Cat Jam Synced), keeping {bpm} intact:
text
https://raw.githubusercontent.com/<YOUR_USERNAME>/<REPO_NAME>/main/catjam/catjam_{bpm}.mp4

📦 Included Assets


File Pattern	Tempo Range	Step	Count
catjam_{bpm}.mp4
	70 BPM – 180 BPM	5 BPM	23 files

📦 Included Assetsالتصدير إلى "جداول بيانات Google"

🚀 Quick Setup

1. Install and enable cat-jam.js in Mystify under Settings → Extensions.
2. Disable Animated Covers if enabled (both extensions share the album cover video slot).
3. Paste the URL Template above into the extension settings and reload.
