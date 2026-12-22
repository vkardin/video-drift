<!-- header:start -->
<p align="center"><img src=".github/assets/banner-en.png" alt="Video Drift: Video in a small window above everything else" width="100%"></p>

<p align="center">
<a href="https://chromewebstore.google.com/detail/bphdaamcfgjhecpjhoklmionmhoemocd"><img src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/button-video-drift-chrome-en.svg" height="46" alt="Chrome"></a>
<a href="https://addons.mozilla.org/firefox/addon/video-drift-floating-player/"><img src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/button-video-drift-firefox-en.svg" height="46" alt="Firefox"></a>
<a href="https://vkardin.github.io/video-drift/"><img src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/button-video-drift-site-en.svg" height="46" alt="Website"></a>
</p>

<p align="center">Chrome, Edge, Opera, Firefox · free · MIT<br>
<b>English</b> · <a href="README.ru.md">Русский</a> · <a href="README.uk.md">Українська</a></p>
<!-- header:end -->

Video Drift pops any web video into a floating window that stays on top while you work. The site's subtitles go with it, the exact second you stopped is remembered for every video, and your notes to the frame export to a tidy Markdown file. Works on YouTube, Twitch, online courses and any other site with HTML5 video. Free, no account needed.

## Install

- **Chrome, Edge, Brave, Opera:** [Chrome Web Store](https://chromewebstore.google.com/detail/bphdaamcfgjhecpjhoklmionmhoemocd)
- **Firefox:** [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/video-drift-floating-player/)
- **Manual install:** zip files for Chrome and Firefox on the [Releases](../../releases) page. Chrome: unzip, open `chrome://extensions`, turn on Developer mode, click *Load unpacked*. Firefox: `about:debugging` → *Load Temporary Add-on*

## Features

- Floating window with its own controls (Document Picture-in-Picture), native PiP as a fallback, or a mini player over the page
- Subtitles drawn by the site (YouTube, Netflix, Video.js, Plyr, JW Player and more) stay with the video
- Remembers the playback position of every video and offers *Continue from 12:34?*
- **Continue** tab: recent unfinished videos with progress and a link to the saved moment. History stays on this device; remove individual videos, clear the list, or disable recording in Settings
- **Bookmarks** tab: all saved videos and notes, searchable by title, site or note. Edit notes, open a saved moment, and export one video or everything to Markdown. Available even on a tab without a video
- Bookmarks with notes to the frame; export one video or everything to Markdown for Obsidian or Notion
- Copy a link that opens the video at the current second
- Seek bar, speed 0.25×–4×, volume presets and hotkeys right in the player
- Shadow mode: opacity 30–100% for the mini player over the page
- Choose which buttons the player shows; English, Русский, Українська; light and dark popup

### Hotkeys

| Action | Keys |
|---|---|
| Float the video / bring it back | <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> on the page |
| Faster / slower | <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>.</kbd> / <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>,</kbd> |
| Bookmark the current moment | <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> |
| In the floating window | <kbd>Space</kbd>, <kbd>←</kbd>/<kbd>→</kbd> ±5 s, <kbd>&lt;</kbd>/<kbd>&gt;</kbd> speed |

## Version 2.0

A dedicated viewing library groups Continue, Watch later and Bookmarks, with search and site filters. Export a JSON backup and merge it back on another installation. The in-page player remembers its position and size, offers expandable controls and an A–B repeat button (set A, set B, click again to clear). Subtitle size, background and bottom offset are adjustable in the popup settings. Select between multiple videos in the current frame. Existing 1.x history and bookmarks remain compatible.

## Repository

| Folder | What is inside |
|---|---|
| [`extension/`](extension) | Extension source (load via `chrome://extensions` → Developer mode → Load unpacked) |
| [`docs/`](docs) | Maintenance notes and README screenshots. The website lives in [vkardin.github.io](https://github.com/vkardin/vkardin.github.io/tree/main/video-drift) |
| [`store/`](store) | Store listing texts and graphics specification |
| [`tools/`](tools) | `build.py` packs the Chrome, Opera and Firefox zips |

## Development checks

```bash
npm ci
npx playwright install chromium
npm test
python3 tools/build.py
```

The tests cover legacy storage, sync quota fallback, history, bookmark editing and search,
Markdown downloads, EN/RU/UK popup layouts, delayed media metadata, and returning the
video from the in-page player with mirrored subtitles. Browser tests use local fixtures
with extension API and media state stubs; live sites, real Document PiP and Firefox
still need manual checks. Set `CHROMIUM_PATH` to use an existing Chromium executable.

## Privacy

Video Drift collects no data and sends nothing anywhere: everything runs on your device. [Privacy policy](https://vkardin.github.io/video-drift/privacy.html).

## Feedback and support

- Bugs and ideas: [GitHub Issues](https://github.com/vkardin/video-drift/issues) or [feedback page](https://vkardin.github.io/video-drift/support.html)
- The program is free. If it helps you, you can support it on [Ko-fi](https://ko-fi.com/vkardin), [Donatello](https://donatello.to/vkardin) or [with crypto](https://vkardin.github.io/video-drift/#donate). A star here helps too.

## License

[MIT](LICENSE) © vkardin

<!-- project-family:start -->
## More programs

<p><a href="https://vkardin.github.io/video-glow/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-video-glow-en.svg" alt="Video Glow: Soft light around the video, in the colours of the picture"></a><a href="https://vkardin.github.io/leveler/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-leveler-en.svg" alt="Leveler: You hear the dialogue, explosions don’t blast"></a><a href="https://vkardin.github.io/snapt/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-snapt-en.svg" alt="Snapt: A screenshot in one key, arrows right on top"></a><a href="https://vkardin.github.io/koly/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-koly-en.svg" alt="Коли Є: When the power goes off, and when it is back"></a><a href="https://vkardin.github.io/porih/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-porih-en.svg" alt="Поріг: A courier’s route right to the door, with the intercom code"></a><a href="https://vkardin.github.io/blackoutmode/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-blackoutmode-en.svg" alt="BlackoutMode: Your laptop lasts until the power is back"></a><a href="https://vkardin.github.io/tukk/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-tukk-en.svg" alt="Tukk: Shake the phone, the flashlight is on"></a><a href="https://vkardin.github.io/klokko/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-klokko-en.svg" alt="Klokko: A calm clock while your phone charges"></a><a href="https://vkardin.github.io/uni-homebot/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-uni-homebot-en.svg" alt="UNI: Your home server answers in Telegram"></a></p>

<p align="center"><a href="https://vkardin.github.io/">All programs</a> · <a href="https://github.com/vkardin">github.com/vkardin</a></p>
<!-- project-family:end -->
