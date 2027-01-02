<p align="center">
  <img src="logo.svg" width="130" alt="EditSphere logo">
</p>

<h1 align="center">EditSphere</h1>

<p align="center">
  Two free panels for Premiere Pro and After Effects, made by a video editor.
</p>

<p align="center">
  <a href="https://github.com/editspherehq/editsphere/releases/download/installers/EditSphere.Composer.Setup.msi"><b>Download Composer</b></a> (1 GB)
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/editspherehq/editsphere/releases/download/installers/EditSphere.Motion.Setup.msi"><b>Download Motion</b></a> (234 MB)
</p>

| | Composer | Motion |
|---|---|---|
| **What it's for** | Finding things and cutting faster | Animating things |
| **Premiere Pro** | Everything | Everything |
| **After Effects** | Yes, with small limits | Tracking only |

You can install one or both. In After Effects, Cut Silences works on the selected layer instead of the whole composition, and .mogrt files can't be added.

## EditSphere Composer

Bring in sounds, pictures, GIFs and videos, and get the boring cuts done, without opening ten browser tabs.

<p align="center">
  <img src="images/composer-cut-silences.png" width="820" alt="Cut Silences in EditSphere Composer: a 2:06 video becomes 1:58, with the pauses marked on the waveform">
</p>
<p align="center">
  <img src="images/composer-my-files.png" width="405" alt="My Files in EditSphere Composer: pictures, videos and sounds from your own folders">
  <img src="images/composer-fake-chat.png" width="405" alt="Fake Chat in EditSphere Composer: an animated Twitch chat">
</p>

**Add to your timeline**

| Tool | What it does |
|---|---|
| **My Files** | Your own folders of sounds, overlays and clips. Search, tag, preview, double-click to add. |
| **Sounds** | Search meme sounds, listen, add. |
| **GIFs & Emotes** | GIFs and stickers from Tenor or GIPHY, and 7TV emotes with a transparent background. |
| **Pictures** | Paste a copied picture, browse Pinterest or YouTube, or get logos, key art, trailers and screenshots of any game on Steam. |
| **Download** | Paste a link from YouTube, Twitch, TikTok, Instagram, X and others. Pick only the part you need. |
| **Fake Chat** | Animated Twitch, Kick, YouTube and Discord chats with a transparent background. |

**Edit what's there**

| Tool | What it does |
|---|---|
| **Cut Silences** | Finds the pauses, shows you what will go, then cuts. It can also keep only the voices you choose, and remove "um", "uh" and an extra "like" (English only). |
| **Remove Background** | Cuts out the picture you selected, right on the timeline. |
| **Upscale** | Makes a small picture 2x or 4x bigger. |
| **Slow Motion** | Smooth 2x or 4x slow motion with a speed ramp. It creates the in-between frames, so it doesn't stutter. |

## EditSphere Motion

Titles, movement and effects you click to add. You can go back and change most of them later.

<p align="center">
  <img src="images/motion-titles.png" width="820" alt="Titles in EditSphere Motion: a preview and a grid of title styles">
</p>
<p align="center">
  <img src="images/motion-animations.png" width="405" alt="Animations in EditSphere Motion, on the Impact page">
  <img src="images/motion-backgrounds.png" width="405" alt="Backgrounds in EditSphere Motion: an animated pool water background">
</p>

| Tool | What it does |
|---|---|
| **Motion** | Slides, zooms, spins, 3D flips, fades, impact shakes and camera moves for any clip. |
| **Titles** | 49 title styles: captions, gaming, bubbly, handwritten, editorial and retro. |
| **Tracking** | Attach a title or picture to a face or object, or lock the whole shot on it. Works in After Effects too. |
| **Transitions** | Whips and shakes, placed on the cut. |
| **Overlays & Effects** | Flashes, flicker, VHS, vignettes and full looks. Text animations and audio effects such as muffled, reverb and censor. |
| **Shapes** | Arrows, circles, underlines, bursts and frames that draw themselves. |
| **Elements** | Picture carousel, number counter, moving cursor and typing search bars or chat boxes. |
| **Backgrounds** | Looping animated backgrounds in your colors. |
| **Faces** | Cartoon expressions that follow a face: sad, happy, mad, shocked, goofy. |
| **Shorts** | Turns a horizontal video into a vertical one, with the facecam and gameplay where you want them. |

## How to install

1. Close Premiere Pro and After Effects.
2. Open the file you downloaded and click **Install**.
3. Open Premiere Pro or After Effects and go to **Window > Extensions > EditSphere Composer** (or **EditSphere Motion**).

Windows may say the publisher is unknown. That's because I don't pay for a signing certificate. If a blue window shows up, click **More info**, then **Run anyway**.

It doesn't ask for an administrator password. It turns on the Adobe setting that allows panels from outside Adobe's store, and that setting stays on if you uninstall.

To remove a panel, uninstall it in Windows Settings like any other program.

## What you need

- Windows 10 or 11, 64-bit. There is no Mac version.
- Premiere Pro or After Effects 2026. Older versions may work, but I haven't tested them.
- A graphics card for Upscale and Slow Motion.

## Good to know

- **Updates:** when there's a new version, an **Update** button shows up inside the panel. You don't need to download the installer again.
- **Fonts:** titles use the fonts installed on your PC. If you don't have the one a style was made with, it shows up in a different font and won't look the same.
- **First time:** the first background removal can take about a minute. After that it's quick.
- **GIPHY** needs a free key of your own. Tenor works right away.
- Only download videos, music and pictures you're allowed to use.

## Credits

Built with FFmpeg, yt-dlp, whisper.cpp, Silero VAD, Real-ESRGAN, RIFE, rembg, OpenCV and Electron. Each one keeps its own license.

Not affiliated with Adobe or any of the sites above.

© EditSphere. All rights reserved. Free to use, please don't resell or re-upload it.
