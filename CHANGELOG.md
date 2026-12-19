# Kuraya — Changelog

Every version of Kuraya, newest first. The version number lives in three places
that must always agree (a test fails the build if they don't):
`pubspec.yaml`, `lib/app_version.dart` and the newest heading below.

Numbering: **MAJOR.MINOR.PATCH** — PATCH = fixes only, MINOR = new features,
MAJOR = a change that breaks settings or data.
**Test versions** carry `-beta.N` (0.9.0-beta.1, 0.9.0-beta.2 …); the app then
shows "(test version)". Drop the suffix for a normal release (1.0.0). Each entry lists the
FEATURE_REGISTRY numbers (#NNNN) that went into it, so every change can be
traced back to its full explanation. Release = raise the number in all three
places, write the entry, `git tag v<number>`.

The Android remote app has its own version and changelog in the Kuraya-Remote
repository.

---

## [2.0.8-beta.45] — 2026-12-19
Everything new since 2.0.8-beta.9, the last public version:

- Subtitles: the local model on your own PC (Gemma) now translates subtitles by default, free and private. DeepSeek is used only when you pick it yourself as Subtitle translator; a saved key alone sends nothing (#2320, #2323).
- Subtitles: local translation is faster and more reliable. A looping answer is stopped after seconds, no line is dropped because of how the model numbers its answers, and a subtitle with empty or untranslated lines is refused instead of saved (#2320, #2322).
- Subtitles for films that are not spoken in Japanese: right-click > "Transcribe + Translate — other language…" and Media Tools > Transcribe Folder ask which language is spoken. Chinese and Korean speech is written down in its own language first and then translated to English (#2315, #2324).
- Subtitles: filter the library by who made the English subtitle (local Gemma or DeepSeek). A film that gets a new subtitle moves to the top of "Recently Added" (#2325, #2317).
- Kuraya Remote: a paired phone or tablet can again browse every drive and pick any folder (Kuraya's own folders and Windows stay closed), and notes from the Remote's "My notes" page are also saved on the PC (#2336, #2311).
- A click outside a small window or menu closes it again, with the left or the right mouse button (#2331).
- The guides and the website now say it right: the local model on your PC translates subtitles by default, and DeepSeek is used only when you pick it yourself (#2340).
- 19 old code files that nothing in the app used any more were moved out of the app (to the trash folder, not deleted) (#2340).

## [2.0.8-beta.44] — 2026-12-19
- Packages updated: `cnativeapi` 0.6.3 → 0.6.2, `nativeapi` 0.6.3 → 0.6.2, `nativeapi_flutter` 0.6.3 → 0.6.2, `window_manager` 0.7.2 → 0.5.2. The window could start completely white, so the window package goes back to the version that worked (#2339).

## [2.0.8-beta.43] — 2026-12-19
- Packages updated: `cnativeapi` 0.6.2 → 0.6.3, `nativeapi` 0.6.2 → 0.6.3, `nativeapi_flutter` 0.6.2 → 0.6.3, `window_manager` 0.5.2 → 0.7.2 (#2338).

## [2.0.8-beta.42] — 2026-12-19
- Packages updated: `safe_local_storage` 2.0.7 → 2.0.8, a package the video player uses (#2337).

## [2.0.8-beta.41] — 2026-12-19
- Remote: a paired phone or tablet can again browse every drive and pick any folder, as before 2.0.5-beta.54. Kuraya's own folder, its cache, your user folder and Windows stay closed; delete still only moves to the trash. A device that is not paired still sees only the shared folders (#2336).

## [2.0.8-beta.40] — 2026-12-19
- Packages updated: `cached_network_image` 4.1.1 → 4.1.2, `file_picker` 13.6.1 → 13.6.3, `path_provider` 2.1.6 → 2.1.7 (#2335).

## [2.0.8-beta.39] — 2026-12-18

## [2.0.8-beta.38] — 2026-12-18

## [2.0.8-beta.37] — 2026-12-18

## [2.0.8-beta.36] — 2026-12-18
- A click outside a small window or menu (for example the right-click menu of a Tube film) closes it again, with the left or the right mouse button. Before, the menu stayed open until you chose something (#2331).

## [2.0.8-beta.35] — 2026-12-18

## [2.0.8-beta.34] — 2026-12-18
- Developer start: after a restart of the running app (Shift+R) the window no longer shows the picture in only the top-left part of the screen (#2329).

## [2.0.8-beta.33] — 2026-12-18

## [2.0.8-beta.32] — 2026-12-18

## [2.0.8-beta.31] — 2026-12-18

## [2.0.8-beta.30] — 2026-12-17
- Subtitles: you can now filter the library by which translator made the English subtitle ("E — English by local Gemma" / "E — English by DeepSeek"), and the Remote has Gemma and DeepSeek sort chips that put those movies first; the Remote now counts a Gemma subtitle as English made by Kuraya (#2325).

## [2.0.8-beta.29] — 2026-12-17
- Speech finding: Chinese and Korean clips are now transcribed with WhisperJAV (Qwen3-ASR), Japanese with Subtitle Edit's engine one clip at a time; AnimeWhisper and the batched recipe are off by default. One function picks the engine, and new settings let you set the WhisperJAV path or bring AnimeWhisper back (#2324).

## [2.0.8-beta.28] — 2026-12-17
- Translation: the local model (Gemma) is now the default everywhere. DeepSeek is used only when you pick it yourself (Subtitle translator or Genre model provider); a saved key alone no longer sends anything to DeepSeek, and with the local translator the app no longer falls back to free Whisper English when no DeepSeek key exists. "Redo old subtitles" costs GPU time only (#2323).

## [2.0.8-beta.27] — 2026-12-17
- Subtitles: the translator now reads every way the local model numbers its answers ("35.", "35:" or "35)"), so no line is dropped and left untranslated; a finished English subtitle with an empty or "[not translated]" line is refused instead of saved (#2322).

## [2.0.8-beta.26] — 2026-12-16
- Movie card (private build only): a small grey box after the E letter shows who translated the English subtitle: DS = DeepSeek, G = Gemma, DS+G when both are there. Hover it to see the file (#2321).

## [2.0.8-beta.25] — 2026-12-16
- Subtitles: a translator note that the local model did not close ("<<?: ...") no longer shows up in the subtitle text (#2320b).

## [2.0.8-beta.24] — 2026-12-16
- Subtitles: with Subtitle translator set to the local model, no line goes to DeepSeek any more, even when a DeepSeek key is saved (#2320).
- Subtitles: local translation is faster - a looping answer is stopped after seconds, and a bulk run swaps to the reserve model once at the end instead of for every clip (#2320).

## [2.0.8-beta.23] — 2026-12-16
- Subtitles: a bulk run can now transcribe every clip first and translate them all afterwards in one go, so the local translator is loaded only once (#2319).

## [2.0.8-beta.22] — 2026-12-16

## [2.0.8-beta.21] — 2026-12-16

## [2.0.8-beta.20] — 2026-12-16

## [2.0.8-beta.19] — 2026-12-16
- A film that gets a new subtitle moves to the top of "Recently Added": its "date added" becomes today. This counts for every new subtitle: made by transcribe + translate (also in big batch runs), downloaded from SexTB, attached as a file, or read from a burned-in subtitle. (#2317)

## [2.0.8-beta.17] — 2026-12-16
- Subtitles for films that are not spoken in Japanese: right-click > "Transcribe + Translate — other language…" and Media Tools > Transcribe Folder now ask which language is spoken (Chinese, Korean, Auto-detect; the folder button also Japanese). Chinese speech is written down in Chinese and then translated to English, instead of being forced into Japanese. A transcript that is named Japanese but written in Chinese or Korean is now translated as what it really is. In a folder with many clips, each clip only uses its own subtitle files, and an English .ass subtitle is never replaced. Running Transcribe Folder again continues where it stopped. (#2315)

## [2.0.8-beta.16] — 2026-12-16
- Developer tool: the monthly update check now checks every Subtitle Edit copy on the PC, sees that a test version (beta, rc) is older than the release, and no longer waits for a click at the end. (#2314)

## [2.0.8-beta.15] — 2026-12-14
- Kuraya Remote: notes written in the Remote's "My notes" page are also saved on the PC (only from a paired device). (#2311)

## [2.0.8-beta.14] — 2026-12-14

## [2.0.8-beta.13] — 2026-12-14

## [2.0.8-beta.12] — 2026-12-14

## [2.0.8-beta.11] — 2026-12-14

## [2.0.8-beta.10] — 2026-12-14

## [2.0.8-beta.9] — 2026-12-14

- Kuraya, the Setup and Kuraya Remote for Windows now start on a Windows PC that has never had the Microsoft Visual C++ runtime. Before, a clean Windows 11 stopped with "MSVCP140.dll was not found". The three runtime files now ship next to the program. (urgent) (#2294)
- Kuraya Remote for Windows no longer crashes when a video starts on some Intel graphics laptops. If a video ever brings the Remote down, the next video plays in safe mode (no graphics-card decoding), so it cannot happen again. (urgent) (#2295)
- Kuraya Remote for Windows: playback is smooth. It no longer stutters every 10 seconds (the Remote kept an unused copy of the whole film list in its settings and rewrote it with every position save), it loads up to 2 GB of the film ahead, and the version number changes with every build. (#2298-#2300, #2297)

## [2.0.8-beta.8] — 2026-12-13

- Every search box: put words in quotes for an exact phrase - "school girl" finds those two words in that order. Without quotes the words may be in any order, as before. (#2293)

## [2.0.8-beta.7] — 2026-12-12

- Updated helper packages to newer versions with bug fixes: web requests (http 1.7.0), file picker (13.6.1), cover image cache, tray menu, HTML/XML reading and logging. No change to how Kuraya works. (#2290)
- Kuraya is now built with Flutter 3.50.2 (it was 3.50.1), a bug-fix update of the framework Kuraya runs on. (#2290)
- Packages updated: `cached_network_image` 4.0.7 → 4.1.1, `file_picker` 13.4.1 → 13.6.1, `html` 0.15.7 → 0.15.8, `http` 1.6.0 → 1.7.0, `talker` 5.2.0 → 5.3.0, `talker_flutter` 5.2.0 → 5.3.0, `tray_manager` 0.9.1 → 0.9.2, `xml` 7.1.0 → 7.2.0.

## [2.0.8-beta.6] — 2026-12-07


## [2.0.8-beta.5] — 2026-12-05 — FlareSolverr only on this PC, and less disk writing

- FlareSolverr set up by Kuraya now listens on this PC only (it was open to the whole network, without a login). (security) (#2288)
- FlareSolverr no longer writes to the disk all the time, and its browser sessions are closed when they are not used and when Kuraya quits. (#2288)
- When Kuraya had to rebuild FlareSolverr it also removed every other stopped Docker container on the PC. It now touches only its own. (#2288)
- The website and the project page now say what Kuraya is in the words people search for: a free JAV movie manager, organizer and scraper for Windows. The site map has every page with today's date. (#2286)

## [2.0.8-beta.4] — 2026-12-03

- FlareSolverr set up by Kuraya now listens on this PC only (it was open to the whole network, without a login). (security) (#2288)
- FlareSolverr no longer writes to the disk all the time, and its browser sessions are closed when they are not used and when Kuraya quits. (#2288)
- When Kuraya had to rebuild FlareSolverr it also removed every other stopped Docker container on the PC. It now touches only its own. (#2288)

## [2.0.8-beta.3] — 2026-12-01


## [2.0.8-beta.2] — 2026-11-29

- The website and the project page now say what Kuraya is in the words people search for: a free JAV movie manager, organizer and scraper for Windows. The site map has every page with today's date. (#2286)

## [2.0.8-beta.1] — 2026-11-29 — Movies imported by title keep their names, a licence, and clearer guides

- Saving a movie that was imported by its title (Edit details > Save) emptied its title, marked it as a DVD-ID movie and renamed its folder and video to 'Title Unknown - Rescrape'. Now it keeps its title, its names and its 'imported by title' mark, so it is never searched on the movie sites. Added genres are saved. (urgent) (#2284)
- Saving in Edit details no longer changes the date a movie was added to today. (#2284)
- Kuraya now has a licence: MIT. Kuraya is provided as is, without any warranty. The video player inside Kuraya (libmpv) keeps its own licence (LGPL version 3); its notice and licence texts now come with Kuraya. (#2283)
- The README, the guide, the release notes, the About box and the first Setup page now say clearly: Kuraya hosts no video and provides no video content, links come from public websites, and you are responsible for your own files. (#2283)
- The guides said that every movie needs its DVD-ID in the file name. That was wrong: a movie without one can be imported by its title (Media Tools > Import folder (no DVD-ID)). The README, both guides, the website and the browser helper's guide now say that a DVD-ID is best, explain the title import and its Japan Femdom title search, and say that with a DeepSeek key the subtitle text is sent to DeepSeek. Buttons that open a web page now say they open it in Edge. (#2283)
- Before each release the guides and the texts in the app are checked against the newest changes. A release stops until that is done. (#2283)

## [2.0.7-beta.3] — 2026-11-29

- Saving a movie that was imported by its title (Edit details > Save) emptied its title, marked it as a DVD-ID movie and renamed its folder and video to 'Title Unknown - Rescrape'. Now it keeps its title, its names and its 'imported by title' mark, so it is never searched on the movie sites. Added genres are saved. (urgent) (#2284)
- Saving in Edit details no longer changes the date a movie was added to today. (#2284)

## [2.0.7-beta.2] — 2026-11-29

- Kuraya now has a licence: MIT. Kuraya is provided as is, without any warranty. The video player inside Kuraya (libmpv) keeps its own licence (LGPL version 3); its notice and licence texts now come with Kuraya. (#2283)
- The README, the guide, the release notes, the About box and the first Setup page now say clearly: Kuraya hosts no video and provides no video content, links come from public websites, and you are responsible for your own files. (#2283)
- The guides said that every movie needs its DVD-ID in the file name. That was wrong: a movie without one can be imported by its title (Media Tools > Import folder (no DVD-ID)). The README, both guides, the website and the browser helper's guide now say that a DVD-ID is best, explain the title import and its Japan Femdom title search, and say that with a DeepSeek key the subtitle text is sent to DeepSeek. Buttons that open a web page now say they open it in Edge. (#2283)
- Before each release the guides and the texts in the app are checked against the newest changes. A release stops until that is done. (#2283)

## [2.0.7-beta.1] — 2026-11-29

- Warashi has been down for weeks. Kuraya now checks it once a day (every 6 hours while it is down) and skips it everywhere while it does not answer, instead of trying it for every actress and movie. It is used again by itself as soon as it answers. (#2282)
- Japan Femdom now finds movies whose page address does not hold the movie code, by the file name written on the page (for example JGW-4873 and JP_old8). A code with a hyphen is searched with a space, because the site's search read the hyphen as 'not'. A code that only says 'volume 46' is never matched to another series' volume 46. (#2281)
- Everything Kuraya opens on the web now goes to Edge, where its browser helper lives: help pages, movie pages, search pages and the helper itself. Your default browser is left for your own browsing. Folders, video files and magnet links open as before. (#2280)
- A movie named by its title (for example Asian_femdom_Queens_Real_Live_2) was not found on Japan Femdom, although the site has it as 'vol. 2'. The scraper now compares only letters and numbers and ignores 'vol'. (#2279)
- The scraper no longer says a movie is 'available on JavHard.net' when that site only repeated the search words. (#2279)
- A page you opened yourself could land in the window the browser helper uses for websites, and the helper closed it within a minute. It now only closes pages it opened itself. Reload the helper in the browser's extension page to get the fix. (#2278)
- The Android build files are updated to what the current Flutter needs (Gradle 9.5.0, Android Gradle Plugin 9.3.1, built-in Kotlin). Nothing changes for the Windows app. (#2277)
- Two files like pg21a and pg21b are now seen as the two parts of one movie, also without a hyphen in the name. The automatic Pre-Inbox run keeps such parts in the Pre-Inbox, so you get the merge offer when you open it. Before, they went to the Inbox as two separate movies. (#2276)
- Pre-Inbox and scraping always go before background subtitles. Two holes let a background transcription start just after Pre-Inbox began, and Pre-Inbox then waited minutes for it. Background subtitle work now waits before every graphics-card job, and Pre-Inbox never waits for a background picture check. (#2275)
- MissAV moved its pictures to a new server, so series cards, tag and genre searches, New Releases and covers from MissAV were empty. They find the pictures on the new server again. (#2274)
- On the series cards in the scraper, a movie you already own now shows the fanart from its own folder. Before, it waited for a picture from the website and stayed empty when the site gave none. (#2273)
- JavGuru gave every movie an empty cover: the site moved its images to a new server. The scraper, the cover pictures, New Releases and the remote now find covers on the new server again. Title, genres and actors were not affected. (#2272)
- Kuraya is now built with Flutter 3.50.1. The tray icon package and its native helper are updated to the versions that work with it. Nothing should change in how it looks or works. (#2270)
- Packages updated: `cnativeapi` 0.5.10 → 0.6.2, `nativeapi` 0.5.10 → 0.6.2, `nativeapi_flutter` 0.5.10 → 0.6.2, `tray_manager` 0.8.3 → 0.9.1.
- New movies that Pre-Inbox moves to the Inbox are put on the Inbox scrape list at once. Before, they could wait up to 5 minutes while a helper program ran, and the log said a scrape was starting when none started. Nothing starts a scrape by itself; you still press Scrape. (#2269)
- Small updates of packages Kuraya is built with. Nothing changes in how it looks or works. (#2268)
- Packages updated: `dbus` 0.8.0 → 0.8.1.
- The file and folder picker package is updated (file_picker 13.4.1). Nothing changes in how it looks or works. (#2267)
- Packages updated: `file_picker` 13.3.3 → 13.4.1.
- When the graphics card can not read a video (some 10-bit, 4:2:2 or MJPEG files), the converter tries it once more with the processor reading it, and the log says why. Before, the file failed. (#2266)
- When Kuraya was closed in an unusual way (its window killed, a crash, the power went off), the next start writes that in the log. (#2263)

## [2.0.6-beta.20] — 2026-11-28 — A site that is down is skipped

- Warashi has been down for weeks. Kuraya now checks it once a day (every 6 hours while it is down) and skips it everywhere while it does not answer, instead of trying it for every actress and movie. It is used again by itself as soon as it answers. (#2282)

## [2.0.6-beta.19] — 2026-11-28 — More movies found on Japan Femdom

- Japan Femdom now finds movies whose page address does not hold the movie code, by the file name written on the page (for example JGW-4873 and JP_old8). A code with a hyphen is searched with a space, because the site's search read the hyphen as 'not'. A code that only says 'volume 46' is never matched to another series' volume 46. (#2281)

## [2.0.6-beta.18] — 2026-11-28 — Edge no longer has to be your default browser

- Everything Kuraya opens on the web now goes to Edge, where its browser helper lives: help pages, movie pages, search pages and the helper itself. Your default browser is left for your own browsing. Folders, video files and magnet links open as before. (#2280)

## [2.0.6-beta.17] — 2026-11-28 — Movies named by title are found on Japan Femdom

- A movie named by its title (for example Asian_femdom_Queens_Real_Live_2) was not found on Japan Femdom, although the site has it as 'vol. 2'. The scraper now compares only letters and numbers and ignores 'vol'. (#2279)
- The scraper no longer says a movie is 'available on JavHard.net' when that site only repeated the search words. (#2279)

## [2.0.6-beta.16] — 2026-11-28 — The browser helper no longer closes your own tabs

- A page you opened yourself could land in the window the browser helper uses for websites, and the helper closed it within a minute. It now only closes pages it opened itself. Reload the helper in the browser's extension page to get the fix. (#2278)

## [2.0.6-beta.15] — 2026-11-28 — Newer Android build tools

- The Android build files are updated to what the current Flutter needs (Gradle 9.5.0, Android Gradle Plugin 9.3.1, built-in Kotlin). Nothing changes for the Windows app. (#2277)

## [2.0.6-beta.14] — 2026-11-28 — Movies in two parts are offered for merging

- Two files like pg21a and pg21b are now seen as the two parts of one movie, also without a hyphen in the name. The automatic Pre-Inbox run keeps such parts in the Pre-Inbox, so you get the merge offer when you open it. Before, they went to the Inbox as two separate movies. (#2276)

## [2.0.6-beta.13] — 2026-11-26 — Pre-Inbox comes first again

- Pre-Inbox and scraping always go before background subtitles. Two holes let a background transcription start just after Pre-Inbox began, and Pre-Inbox then waited minutes for it. Background subtitle work now waits before every graphics-card job, and Pre-Inbox never waits for a background picture check. (#2275)

## [2.0.6-beta.12] — 2026-11-26 — MissAV pictures are back

- MissAV moved its pictures to a new server, so series cards, tag and genre searches, New Releases and covers from MissAV were empty. They find the pictures on the new server again. (#2274)

## [2.0.6-beta.11] — 2026-11-26 — Series cards show your own fanart

- On the series cards in the scraper, a movie you already own now shows the fanart from its own folder. Before, it waited for a picture from the website and stayed empty when the site gave none. (#2273)

## [2.0.6-beta.10] — 2026-11-26 — JavGuru covers are back

- JavGuru gave every movie an empty cover: the site moved its images to a new server. The scraper, the cover pictures, New Releases and the remote now find covers on the new server again. Title, genres and actors were not affected. (#2272)

## [2.0.6-beta.9] — 2026-11-25 — Built with Flutter 3.50.1

- Kuraya is now built with Flutter 3.50.1. The tray icon package and its native helper are updated to the versions that work with it. Nothing should change in how it looks or works. (#2270)
- Packages updated: `cnativeapi` 0.5.10 → 0.6.2, `nativeapi` 0.5.10 → 0.6.2, `nativeapi_flutter` 0.5.10 → 0.6.2, `tray_manager` 0.8.3 → 0.9.1.

## [2.0.6-beta.8] — 2026-11-25 — No more held Inbox list

- New movies that Pre-Inbox moves to the Inbox are put on the Inbox scrape list at once. Before, they could wait up to 5 minutes while a helper program ran, and the log said a scrape was starting when none started. Nothing starts a scrape by itself; you still press Scrape. (#2269)

## [2.0.6-beta.7] — 2026-11-25 — Small package updates

- Small updates of packages Kuraya is built with. Nothing changes in how it looks or works. (#2268)
- Packages updated: `dbus` 0.8.0 → 0.8.1.

## [2.0.6-beta.6] — 2026-11-24 — File picker update

- The file and folder picker package is updated (file_picker 13.4.1). Nothing changes in how it looks or works. (#2267)
- Packages updated: `file_picker` 13.3.3 → 13.4.1.

## [2.0.6-beta.5] — 2026-11-24 — Converting files the graphics card can not read

- When the graphics card can not read a video (some 10-bit, 4:2:2 or MJPEG files), the converter tries it once more with the processor reading it, and the log says why. Before, the file failed. (#2266)

## [2.0.6-beta.4] — 2026-11-22 — The ImgBB key comes from Settings


## [2.0.6-beta.3] — 2026-11-21 — The log says how Kuraya last closed

- When Kuraya was closed in an unusual way (its window killed, a crash, the power went off), the next start writes that in the log. (#2263)

## [2.0.6-beta.2] — 2026-11-21 — Stricter checks for the code


## [2.0.6-beta.1] — 2026-11-21 — Security update for the Remote, and better subtitles

### After you update: do this once, or the Remote can not connect

Watch it in 39 seconds: [Pair the Remote (video)](https://github.com/Fetterbr61/Kuraya/releases/download/v2.0.6-beta.1/Kuraya-Pair-the-Remote.mp4)

1. Update Kuraya on the PC to this version.
2. Install the new Kuraya Remote on your phone, tablet or laptop. An older Remote can not connect.
3. On the PC: open Settings > Network > Kuraya Remote and press **Pair a device**. Kuraya shows a 6-digit code for 2 minutes.
4. In the Remote: open Settings, press **Pair with Kuraya**, type the code and press Pair.

Why: from now on only devices that you paired can reach your library. Before, any device on your network could.
Did the code run out? Press Pair a device again and type the new code. You pair each device one time only.

### The Remote also works away from home

The Remote (Android and Windows) can reach your PC from anywhere, not only in the same house:

1. Install the free Tailscale app (tailscale.com) on the PC and on the phone, tablet or laptop. Sign in with the same account on both.
2. At home, pair the Remote first (see above) and let it find the PC once.
3. In the Remote: Settings > switch on **Use away from home (Tailscale)**.

At home the Remote uses your Wi-Fi. Away it switches to Tailscale by itself. Nothing is opened to the internet: Tailscale connects only your own devices, encrypted. Streaming away uses the upload speed of your home internet; switch on Smooth mode in the Remote if it stutters.

- When a phone, tablet or PC that is not paired tries to connect, Kuraya on the PC says so in a bar, with a button to pair it. (#2259) (security)
- The Remote app says "Not paired with Kuraya yet" with the steps and a Pair button, instead of a technical error. (#2259) (security)
- Please update Kuraya AND the Kuraya Remote app (phone, tablet, Windows). This version closes two security holes in the Remote server: a device on your network could read or remove files on the PC. The Remote must now be paired once with a code: in Kuraya open Settings > Network > Pair a device. (security)
- When a PC guard for the graphics card is installed, Kuraya asks it before it uses the card. If another program has the card, the job waits and the Task Console shows why, with a Start anyway button. Without the guard nothing changes. (#2258)
- A paired Remote showed "Refresh failed" when the old HTTP login was switched on. Fixed. (#2257) (security)
- Pairing the Remote failed with "expired code" when the old HTTP login was switched on. The old login now applies only when pairing is switched off. (#2257) (security)
- The Kuraya Remote must now be paired once. In Kuraya open Settings > Network and click Pair a device; type the 6-digit code in the Remote app. Devices that are not paired can no longer use Kuraya. Update the Remote app too: an older Remote can not pair. (#2257) (security)
- The Remote can now only open, play and move to the trash files inside your movie folders: the library folders, the inbox, the pre-inbox and the duplicates folder. Before, a device on the same network could read or remove any file on the PC while Kuraya ran. To browse another folder from the phone (for example a download folder), add it in Settings > Network > Remote folders. (#2256) (security)
- Help has a new entry, Give feedback. It opens a short form in your browser: what works, what broke, what is missing. It takes two minutes. (#2255)
- The Kuraya page on GitHub now has a short feedback form, a bug form and a place to ask questions. The links are at the top of the page. (#2254)
- The local model for genres, sorting and series names is now Gemma 4 (the uncensored build), the same model that already reads the pictures. Before, two different models took turns on the graphics card, and each change cost loading time. If you chose a model yourself in Settings, your choice is kept. (#2253)
- When a movie still has no story or no genres after the first sites, Idle Genre Re-scrape now asks the other sites too, one at a time in your priority order - also the specialised sites that are switched off for a normal scrape. It stops as soon as the movie has both. Settings > "Idle re-scrape: ask the other sites too" switches this off. (#2252)
- Some sites (JavLibrary, MissAV, JavTrailers) only open through the Kuraya add-on in Edge or Chrome. When the browser is closed, Kuraya now opens it by itself and waits for the add-on, at most once every 5 minutes. Settings > "Open the browser when a site needs it" switches this off. (#2251)
- Idle Genre Re-scrape waits while the browser add-on is not connected. Before, it went on, saved an empty result for each movie and marked the movie as done. (#2251) (urgent)
- When a movie has its subtitle as an .ass, .ssa or .vtt file next to the video, "Transcribe + Translate" now makes that text into the standard .srt subtitle instead of transcribing the sound. English text is ready at once; another language is translated. The original file is not changed. (#2250)
- Movies that are not in the Inbox or the library (an imported folder somewhere else) now also get subtitles, last in line. (#2250)
- A built-in or side subtitle is named by the language of most of its lines, so a few lines in another language no longer decide. (#2250)
- A movie that was imported with only a title (no DVD-ID) is no longer searched for on websites by Idle Genre Re-scrape, Metadata Backfill or the Doctor Guard. No site can find such a movie, and the search rewrote its information file with wrong values. (#2249) (urgent)
- When any scrape saves a movie without a DVD-ID, its information file keeps what makes it title-only: the ID type, the original file name and where the title came from. (#2249)
- A movie whose transcription failed once was marked "no speech" and never tried again, although it had normal sound. Now a failure is tried again, and the movie is only marked after 3 failures in a row. A finished subtitle clears the count. (#2248)
- A built-in subtitle without a language label: Thai and Russian are now recognised by their letters, and text in Latin letters is only called English when it holds common English words. Otherwise the file is named as unknown, so it never counts as the movie's English subtitle. (#2248)
- An .mkv with old sound (wmapro, wmav2) is now turned into .mp4: the picture is copied without loss and only the sound is converted. Before, the file stayed .mkv. (#2247)
- An .mkv with old video (wmv, vc1) is now converted to .mp4 the same way a .wmv file is. (#2247)
- An .mkv with built-in text subtitles: the subtitles are first saved as .srt files next to the movie (an existing subtitle file is never overwritten), then the movie becomes .mp4. A built-in track that is only an advert (a few lines with a web address) is not saved as a subtitle. Picture subtitles cannot be saved as .srt, so those files stay .mkv. The old .mkv goes to NMP_Trash as always. (#2247)
- When you start the converter yourself, ticking another box in the Task Console no longer pauses it. Before, it was paused because the Converter box had no tick. (#2246)
- When Auto pauses the converter, its card now says why ("Auto - the Converter box is off", "Auto - a Pre-Inbox run is active", "Auto - the PC is in use") instead of "Held by you". (#2246)
- The converter now waits for subtitle work. While movies are being transcribed and translated, compression holds and shows "waiting for subtitles"; it starts by itself when the subtitle work is finished. A file that is already being compressed finishes first. (#2245)
- Subtitles have fewer sound lines. When several lines in a row are only sounds (moans, breathing, kissing), the first one stays and the repeats are left out. Spoken lines are never removed. Subtitles you already have keep their sound lines until they are translated again. (#2243)
- Local translation (used without a DeepSeek key, or when the balance is used up): a line the main model does not translate is now sent to the uncensored Gemma 4 model when it is installed. A refusal sentence from a model is never shown as a subtitle. (#2244)
- The series view rebuilt itself about five times a second without end: it asked the AI to translate 5,401 series names again and again, got nothing back, threw its list away and built it again for all ~19,000 movies. That is why sorting felt slow and why pictures were slow to appear. Names that cannot be translated are now asked about once, and the view only rebuilds when translations really arrived. (#2242)
- In the full file editor, a movie without fanart now has a "Create fanart…" button. Pick a frame of the video (5 suggested frames or a time slider), choose a picture file, or open a Google image search and paste the image address. The picture is saved as the movie's fanart; an existing fanart is never overwritten. (#2240)

## [2.0.5-beta.58] — 2026-11-21 — Kuraya takes turns with other programs on the graphics card

- When a PC guard for the graphics card is installed, Kuraya asks it before it uses the card. If another program has the card, the job waits and the Task Console shows why, with a Start anyway button. Without the guard nothing changes. (#2258)

## [2.0.5-beta.57] — 2026-11-19 — The paired Remote loads the library

- A paired Remote showed "Refresh failed" when the old HTTP login was switched on. Fixed. (#2257) (security)

## [2.0.5-beta.56] — 2026-11-19 — Pairing works with the old login switched on

- Pairing the Remote failed with "expired code" when the old HTTP login was switched on. The old login now applies only when pairing is switched off. (#2257) (security)

## [2.0.5-beta.55] — 2026-11-19 — Pair your Remote with a code

- The Kuraya Remote must now be paired once. In Kuraya open Settings > Network and click Pair a device; type the 6-digit code in the Remote app. Devices that are not paired can no longer use Kuraya. Update the Remote app too: an older Remote can not pair. (#2257) (security)

## [2.0.5-beta.54] — 2026-11-19 — The Remote reaches only your movie folders

- The Remote can now only open, play and move to the trash files inside your movie folders: the library folders, the inbox, the pre-inbox and the duplicates folder. Before, a device on the same network could read or remove any file on the PC while Kuraya ran. To browse another folder from the phone (for example a download folder), add it in Settings > Network > Remote folders. (#2256) (security)

## [2.0.5-beta.53] — 2026-11-19 — Give feedback from the app

- Help has a new entry, Give feedback. It opens a short form in your browser: what works, what broke, what is missing. It takes two minutes. (#2255)

## [2.0.5-beta.52] — 2026-11-19 — Tell us what you think

- The Kuraya page on GitHub now has a short feedback form, a bug form and a place to ask questions. The links are at the top of the page. (#2254)

## [2.0.5-beta.51] — 2026-11-18 — One local model

- The local model for genres, sorting and series names is now Gemma 4 (the uncensored build), the same model that already reads the pictures. Before, two different models took turns on the graphics card, and each change cost loading time. If you chose a model yourself in Settings, your choice is kept. (#2253)

## [2.0.5-beta.50] — 2026-11-18 — Idle re-scrape asks more sites

- When a movie still has no story or no genres after the first sites, Idle Genre Re-scrape now asks the other sites too, one at a time in your priority order - also the specialised sites that are switched off for a normal scrape. It stops as soon as the movie has both. Settings > "Idle re-scrape: ask the other sites too" switches this off. (#2252)

## [2.0.5-beta.49] — 2026-11-18 — Kuraya opens the browser when a site needs it

- Some sites (JavLibrary, MissAV, JavTrailers) only open through the Kuraya add-on in Edge or Chrome. When the browser is closed, Kuraya now opens it by itself and waits for the add-on, at most once every 5 minutes. Settings > "Open the browser when a site needs it" switches this off. (#2251)
- Idle Genre Re-scrape waits while the browser add-on is not connected. Before, it went on, saved an empty result for each movie and marked the movie as done. (#2251) (urgent)

## [2.0.5-beta.48] — 2026-11-18 — A subtitle file next to the movie is used

- When a movie has its subtitle as an .ass, .ssa or .vtt file next to the video, "Transcribe + Translate" now makes that text into the standard .srt subtitle instead of transcribing the sound. English text is ready at once; another language is translated. The original file is not changed. (#2250)
- Movies that are not in the Inbox or the library (an imported folder somewhere else) now also get subtitles, last in line. (#2250)
- A built-in or side subtitle is named by the language of most of its lines, so a few lines in another language no longer decide. (#2250)

## [2.0.5-beta.47] — 2026-11-18 — Movies without a DVD-ID are left alone by the background jobs

- A movie that was imported with only a title (no DVD-ID) is no longer searched for on websites by Idle Genre Re-scrape, Metadata Backfill or the Doctor Guard. No site can find such a movie, and the search rewrote its information file with wrong values. (#2249) (urgent)
- When any scrape saves a movie without a DVD-ID, its information file keeps what makes it title-only: the ID type, the original file name and where the title came from. (#2249)

## [2.0.5-beta.46] — 2026-11-18 — A failed transcription is tried again

- A movie whose transcription failed once was marked "no speech" and never tried again, although it had normal sound. Now a failure is tried again, and the movie is only marked after 3 failures in a row. A finished subtitle clears the count. (#2248)
- A built-in subtitle without a language label: Thai and Russian are now recognised by their letters, and text in Latin letters is only called English when it holds common English words. Otherwise the file is named as unknown, so it never counts as the movie's English subtitle. (#2248)

## [2.0.5-beta.45] — 2026-11-18 — Every .mkv can become .mp4

- An .mkv with old sound (wmapro, wmav2) is now turned into .mp4: the picture is copied without loss and only the sound is converted. Before, the file stayed .mkv. (#2247)
- An .mkv with old video (wmv, vc1) is now converted to .mp4 the same way a .wmv file is. (#2247)
- An .mkv with built-in text subtitles: the subtitles are first saved as .srt files next to the movie (an existing subtitle file is never overwritten), then the movie becomes .mp4. A built-in track that is only an advert (a few lines with a web address) is not saved as a subtitle. Picture subtitles cannot be saved as .srt, so those files stay .mkv. The old .mkv goes to NMP_Trash as always. (#2247)

## [2.0.5-beta.44] — 2026-11-18 — A converter you started is not paused by Auto

- When you start the converter yourself, ticking another box in the Task Console no longer pauses it. Before, it was paused because the Converter box had no tick. (#2246)
- When Auto pauses the converter, its card now says why ("Auto - the Converter box is off", "Auto - a Pre-Inbox run is active", "Auto - the PC is in use") instead of "Held by you". (#2246)

## [2.0.5-beta.43] — 2026-11-18 — Fewer sound lines in subtitles; the converter waits for subtitle work

- The converter now waits for subtitle work. While movies are being transcribed and translated, compression holds and shows "waiting for subtitles"; it starts by itself when the subtitle work is finished. A file that is already being compressed finishes first. (#2245)
- Subtitles have fewer sound lines. When several lines in a row are only sounds (moans, breathing, kissing), the first one stays and the repeats are left out. Spoken lines are never removed. Subtitles you already have keep their sound lines until they are translated again. (#2243)
- Local translation (used without a DeepSeek key, or when the balance is used up): a line the main model does not translate is now sent to the uncensored Gemma 4 model when it is installed. A refusal sentence from a model is never shown as a subtitle. (#2244)

## [2.0.5-beta.42] — 2026-11-15 — The series view no longer rebuilds itself all the time

- The series view rebuilt itself about five times a second without end: it asked the AI to translate 5,401 series names again and again, got nothing back, threw its list away and built it again for all ~19,000 movies. That is why sorting felt slow and why pictures were slow to appear. Names that cannot be translated are now asked about once, and the view only rebuilds when translations really arrived. (#2242)

## [2.0.5-beta.41] — 2026-11-15 — Make a fanart for a movie that has none; guard for JDownloader

- In the full file editor, a movie without fanart now has a "Create fanart…" button. Pick a frame of the video (5 suggested frames or a time slider), choose a picture file, or open a Google image search and paste the image address. The picture is saved as the movie's fanart; an existing fanart is never overwritten. (#2240)

## [2.0.5-beta.40] — 2026-11-14 — Deleted movies leave the list, faster sorting, a shorter log

- **Everything since the last public version (2.0.5-beta.34):** this release covers 2.0.5-beta.35, 2.0.5-beta.36, 2.0.5-beta.37, 2.0.5-beta.38, 2.0.5-beta.39 and 2.0.5-beta.40. The points below sum it up.
- A movie you delete, or whose folder you move away in Windows, now leaves Kuraya's list at once. Before, it could stay until the next start, and a new download with the same folder name never got subtitles. (#2227)
- Sorting the library by "Recently added" is instant (it took about half a second each time), and the actor list is built in about half the time. (#2232, #2233)
- The log is about half as long: the browser extension's repeated reports are written once and then counted. (#2229)
- Kuraya keeps a history of the moments it stopped responding, so the cause can be found. (#2232)
- Kuraya is built with the newest small updates of the packages it uses (bug fixes only, no new features and no version-limit changes). (#2234)
- Packages updated: `cached_network_image` 4.0.6 → 4.0.7, `file_picker` 13.3.2 → 13.3.3, `image` 4.12.0 → 4.13.1.

## [2.0.5-beta.39] — 2026-11-14 — The actor list is built faster

- Building the actor list (at start and after the library changes) now checks each name once instead of twice, so it takes about half as long. The list itself is the same. (#2233)

## [2.0.5-beta.38] — 2026-11-14 — Sorting by "Recently added" is instant

- Sorting the library by "Recently added" took about half a second every time the grid was sorted again, and the window could not react meanwhile. It now takes a few milliseconds, with exactly the same order. (#2232)
- Kuraya keeps a history of the moments it stopped responding, so they can be counted and their cause found (before, each start threw the old record away). (#2232)

## [2.0.5-beta.37] — 2026-11-14 — The log is half as long

- The browser extension reports to Kuraya about every 90 seconds, and Kuraya wrote every report to the log - almost half of all log lines said the same thing again. Kuraya now writes a line only when something changed, plus one short "the extension is alive" line every 10 minutes. A cookie that did not change is no longer saved to disk again. (#2229)

## [2.0.5-beta.36] — 2026-11-14 — A rejected GitHub token is asked about once


## [2.0.5-beta.35] — 2026-11-14 — A deleted movie really leaves the list

- A movie you deleted, or whose folder you moved somewhere else, could stay in Kuraya's list until the next start. Windows reports a folder that is moved away as a removed file, so Kuraya did not notice it was gone. The movie now leaves the list at once, both when you delete it in Kuraya and when the folder is moved away in Windows. (#2227)
- Subtitles: a movie folder that no longer exists was put on the list of folders that are skipped for ever - a list meant only for a drive that does not answer. A new download with the same folder name then never got subtitles, and the log warned about the deleted movie once a minute. A folder that is gone is now simply left out, and the old list is cleaned of such folders at the next start. (#2227)

## [2.0.5-beta.34] — 2026-11-13 — Delete only takes the movies you can see

- **Everything since the last public version (2.0.5-beta.20):** this release covers beta.21 to beta.34. The points below sum it up.
- New in Media Tools: **Import folder (no DVD-ID)**. Point it at a folder of loose movie files and every movie gets its own folder on the same drive, with its subtitles, the file name as title, the folder name as series and a cover picture taken from the movie itself (how far in is a setting, 30 % by default). You can first see a plan without anything being moved. Kuraya can also look each title up on japanfemdom.net and show you the posts it found - a match is only used when you click it. (#2225)
- The video converter is much better: it works on up to three movies at the same time, checks free space before every file (and clears only its own old originals if a drive is short), stops early when a movie would not get smaller, and remembers files that do not shrink. The converter console shows what was found in a folder you add and why files were left out, and you can drop more folders in while a conversion is running. Old RealMedia and WMV files, also ones with several video tracks, are now handled. (#2206, #2207)
- Moving several movies to another drive no longer leaves each one behind in the list at its old place, so the sizes you see stay right. (#2224)
- The Android remote: panels that slide up now end above Android's own bottom bar, so everything in them can be reached.
- Kuraya is built with a newer Flutter, and a folder path that is too long for Windows now gives a clear error instead of a crash. Help -> Packages used lists every package Kuraya is built with and what it does. (#2206, #2207)
- A movie you selected earlier no longer comes along when a filter hides it. Before, choosing three movies to delete often showed a fourth in the list: one still selected from before, hidden by a filter such as Flags. Now a selection only holds movies shown in the grid, and the log says which hidden ones were let go. (urgent) (#2226)

## [2.0.5-beta.33] — 2026-11-12 — Import movies that have no DVD-ID

- New button in Media Tools: **Import folder (no DVD-ID)**. Point it at a folder of loose movie files and every movie gets its own folder on the same drive, with its subtitles, the file name as title, the folder name as series and a cover picture taken from the movie itself (how far in is a setting, 30 % by default). You can first see a plan without anything being moved. (#2225)
- Optionally Kuraya looks each title up on japanfemdom.net and shows you the posts it found, with cover, file name, size and length. A match is only used when you click it. (#2225)

## [2.0.5-beta.32] — 2026-11-10 — Moved movies no longer stay behind at their old place

- Moving several movies to another drive left each one behind in the list at its OLD place as well. In that view they counted as 0 GB, so after moving 100 GB from K: to D: the next selection on K: showed the wrong amount. A multi-movie move now takes the old place out of the list at once, and when a folder disappears the list always drops it, even if the database already had. (#2224)

## [2.0.5-beta.31] — 2026-11-09 — Tube favourites get their pictures back


## [2.0.5-beta.30] — 2026-11-09 — Tube thumbnails no longer drop out in the middle of a search


## [2.0.5-beta.29] — 2026-11-09 — RealMedia files in added folders are converted

- Converter: in a folder you add, RealMedia files (.rm, .rmvb) and a dozen other old video types counted as "not a video" and were left out, although the library pass converts them. They are now included, and so are .ram files that are really whole RealMedia movies (a .ram that is only a link is still left out). (#2220)
- Remote: Android's own bottom bar (back / home) covered the bottom of every panel that slides up, so for example the Tube sites could not be ticked or unticked. Every such panel now ends above that bar, and the Tube filter panel scrolls when it does not fit (remote 2.0.5-beta.4). (#2221)

## [2.0.5-beta.28] — 2026-11-09 — the converter finds the picture in WMVs with several video tracks

- Converter: some old WMV files hold several video tracks of which only one has the picture. The converter always took the first track, so the new file had sound but no picture and was thrown away by the final check. It now uses the track that holds the picture. (#2219)

## [2.0.5-beta.27] — 2026-11-09 — the converter remembers files that will not get smaller

- Converter: a file from a folder you add that turns out not to get smaller is now remembered. When you add the folder again it is left out (the folder report says how many), so the converter no longer spends 10-15 minutes re-trying the same files. A file you drop on its own is still tried. (#2218)

## [2.0.5-beta.26] — 2026-11-09 — converter lanes no longer mix each other up

- Converter: when a CPU helper had to wait for the graphics card, its job could run with the GPU lane's settings. Two old WMV/AVI files were wrongly marked as failed, and one movie was fully converted and then thrown away (it will be converted again). Each job now always runs as the lane that started it. The helpers also re-encode old WMV/AVI files themselves instead of waiting for the graphics card, keep working while the GPU lane re-encodes one, and a file the graphics card cannot unpack is tried once more with the processor unpacking it. (#2217)

## [2.0.5-beta.25] — 2026-11-09 — the converter shrinks three movies at once

- The video converter now works on up to three movies at the same time: one on the graphics card as before, and two more where the processor unpacks the video and the graphics card still encodes it. Measured on a 1080p movie: 31.4x realtime instead of 17.9x - about 75 % faster. The number of extra jobs is a setting ("Converter: extra CPU jobs", 0-2). Every movie gets the same checks as before. (#2216)

## [2.0.5-beta.24] — 2026-11-09 — the converter gives up early, Tube thumbnails and links fixed

- The converter no longer encodes a whole movie only to find it would not be smaller: it now stops as soon as that is clear (from 15 % in) and skips the file, and its estimate before starting knows that an HEVC or AV1 file shrinks much less than an H.264 one. (#2213)

## [2.0.5-beta.23] — 2026-11-09 — see what a folder holds before converting, dropped files go first

- Converter console: after you choose or drop folders, a window shows each folder's full path, how many subfolders and files were searched, the videos (and GB) per subfolder, and what was left out and why - not a video (by file type), already in the list, a folder that could not be read, unfinished downloads, or "the folder is empty". Nothing is added until you press "Queue N video(s)". (#2211)
- "Convert dropped" now works while a conversion is running: the running job does the dropped files right after the file it is on, then goes on with its own work. Before, the button was greyed out and the files just waited. If the run ends first, the dropped files start by themselves. (#2212)

## [2.0.5-beta.22] — 2026-11-08 — compress a folder outside the library, never a full drive

- The converter checks free space before every file, both where it encodes (C:) and on the movie's drive. When a drive is short, it deletes only its own old originals from NMP_Trash, oldest first; everything else in NMP_Trash keeps the 30-day rule. If there is still not enough room, the file is skipped and the log says so - a compress never runs a drive full. (#2210)

- Converter console: "Choose folder…" picks any folder, also outside the library, and queues every video in it and its subfolders for compressing, in alphabetical order. You can also drag several folders in at once. The button is there while a conversion runs too; press "Convert dropped" when it is done. The originals go to NMP_Trash on the same drive, as before. (#2209)

## [2.0.5-beta.21] — 2026-11-08 — Flutter 3.47.9, newer build packages

- Kuraya is built with Flutter 3.47.9. A folder path that is too long for Windows now gives a clear error instead of a crash. (#2206)
- Three build packages are updated (objective_c, code_assets, native_toolchain_c). (#2206)
- "Coming in the next version" starts empty again at every public release. (#2205)
- Help -> Packages used shows every package Kuraya is built with, what it does and its version history. The README and the website link to it too. (#2207)
- Packages updated: `objective_c` 9.6.2 → 9.6.3.

## [2.0.5-beta.20] — 2026-11-07 — tray icon, closing finishes the current movie, one search rule, fewer freezes

- The extra "anime-whisper transcribe" box no longer appears next to a transcribe job. (#2204)

**Also in this release (everything since 2.0.5-beta.5):**

- After this update Kuraya runs ONE full library scan at the first start, so the movie flags (NMP, fanart, poster) are right. Let it finish.
- System tray: Kuraya now has a tray icon with a right-click menu, live status and a Scan menu, and it keeps working when Kuraya runs as administrator.
- Closing: the X button and Quit no longer cut off Whisper, ffmpeg or other helper programs. Every job finishes the movie it is working on, Kuraya shows what it is finishing, then it closes by itself.
- Transcribing runs only when you turn it on: scraping no longer starts it. New movies wait until Transcribe or Auto is switched on in the Task Console.
- Task Console: one box per job, and Actor Photos & Bios is now a box like the others.
- Search: every search box follows the same rule (space = all words, comma = any of them) and looks the same, with a clear button.
- Fewer freezes: at startup, while a folder is being worked on, in Clean Cache, and when the phone remote refreshes its list or starts a movie.
- Actor photos: javmodel and XCITY are new sources for photos and bios, and an unreachable site no longer marks an actress as "no photo found".
- Sort By Badge Letters: "N - Missing NMP" and "F - Missing Fanart" no longer list movies that have those files.
- Editing: a picture you set as fanart stays fanart, picture-quality words are no longer shown as genres, and Edit several movies can show each movie's pictures.
- Kuraya starts maximized, the logo is on more pages, and Help has a manual of every button in 12 chapters.
- Phone remote: the inbox no longer shows every movie as missing subtitles, and an error at start-up is gone.
- Help -> Report a problem points to a "Coming in the next version" page.
- docs/PACKAGES.md lists every package Kuraya uses, what it does and its version history. 11 packages and the tray packages are updated.

## [2.0.5-beta.19] — 2026-11-06 — one box per job

- Transcribe + Translate from the right-click menu now shows one box in the Task Console instead of one for the batch and one for the movie. (#2204)

## [2.0.5-beta.18] — 2026-11-06 — transcribing only when you turn it on

- Scraping no longer starts transcribing by itself. New movies wait until Transcribe or Auto is switched on in the Task Console. (#2203)

## [2.0.5-beta.17] — 2026-11-05 — tray package updated, package list

- The tray packages are updated; the new version fixes tray icons when Kuraya runs as administrator. (#2202)
- New: docs/PACKAGES.md lists every package, what it does and its version history. (#2201)
- Removed the package `process`, which nothing used. (#2202)
- Packages updated: `cnativeapi` 0.5.2 → 0.5.10, `nativeapi` 0.5.2 → 0.5.10, `nativeapi_flutter` 0.5.2 → 0.5.10.

## [2.0.5-beta.16] — 2026-11-05 — packages updated

- 11 Flutter packages updated, including the ones that keep the PC awake and check the network connection. (#2200)
- Packages updated: `connectivity_plus` 7.3.1 → 7.3.2, `dbus` 0.7.15 → 0.8.0, `wakelock_plus` 1.8.0 → 1.8.2.

## [2.0.5-beta.15] — 2026-11-05 — Quit really closes

- Quit no longer waits forever: the background subtitle watcher counted as a running program, so Kuraya never closed by itself. (#2198)
- Automatic Inbox scrapes start as soon as the machine is idle instead of always waiting 5 minutes. (#2198)

## [2.0.5-beta.14] — 2026-11-05 — starts maximized

- Kuraya starts maximized instead of in a half-size window. (#2197)
- The Media Tools header no longer overflows in a narrow window. (#2197)

## [2.0.5-beta.13] — 2026-11-05 — owned list scan moved


## [2.0.5-beta.12] — 2026-11-05 — tray menu fixed, closing shows what happens

- Quit and the X button now show at once what Kuraya is finishing, instead of showing nothing until you pressed Quit a second time. (#2193)
- The tray menu has a Scan menu: full library scan, library sync, process inbox, metadata backfill and Doctor. 'Start Scanning' only ever started the metadata backfill. (#2195)
- Scraper Status in the tray and the status icon on the toolbar now open the Scraper tab; they did nothing. (#2195)
- Clicking the tray icon brings back a minimized window. The tray menu shows how many jobs are running instead of 'Idle' while a job runs. (#2195)
- Detach from Tray no longer makes the X button close Kuraya without asking and cut off the movie in progress. (#2195)

## [2.0.5-beta.11] — 2026-11-05 — tray menu shows live status

- The tray menu showed 'Server: stopped' and an old list status for the whole session; it is now rebuilt from the live state every time you open it. (#2194)

## [2.0.5-beta.10] — 2026-11-05 — closing Kuraya finishes the current movie

- Closing Kuraya (the X button or Quit in the tray menu) no longer cuts off Whisper, ffmpeg or the other helper programs. Every running job finishes the movie it is working on, then Kuraya closes by itself. While it waits the window hides to the tray; the tray menu and a small status window show what is left, and **Quit now** stops everything at once. (#2193)

## [2.0.5-beta.9] — 2026-11-05 — tray icon, faster start

- Kuraya now shows its icon in the system tray (next to the clock) with a right-click menu; before, the tray code existed but was never started. Closing with the X still asks before quitting. (#2192)
- Tray icon library updated to 0.8.3: the icon keeps working when Kuraya runs as administrator. (#2190)

## [2.0.5-beta.8] — 2026-11-05 — fewer window freezes while a folder is being worked on

- The window no longer freezes (a measured 11 seconds) while Kuraya updates a movie folder that another tool is busy writing to: the folder check now reads the disk without holding the window. (#2187)
- Male actors no longer show a woman's photo in the scraper: three old wrong photos were moved to the quarantine folder. (#2186)

## [2.0.5-beta.7] — 2026-11-03 — the logo on every page, a chaptered button manual, Actor Photos as a Task Console box

- Startup no longer freezes the window for several seconds when the year/date check runs (it read hundreds of files in one go); the freeze report now also lists what ran just before a stall. (#2184)
- Actor photo scraper: while Warashi is down, the "source was unreachable" line is shown once at the start instead of for every actress. (#2183)
- The faint Kuraya logo is now the background of Settings, Media Tools, Tube Search and the Local & LAN browser too, not only the main screen (#2156)
- Help → What every button does: the full list is now a manual with 12 chapters in the order you meet them in Kuraya (Getting started, Main screen, a movie, Inbox, Scraping, ... Settings), with the names you see on screen (#2157)
- Task Console: Actor Photos & Bios is now a box like the others. Tick it to fetch photos and bios for the actors waiting in the queue, untick it to stop; nothing in the queue is lost. The actors of the movie open in the scraper window still get their photos straight away (#2158)
- Actor photos: when a photo site cannot be reached (Warashi has been down since late October), an actress is no longer marked 'no photo found' - she is tried again later instead of being given up on (#2159)
- Actor photos: javmodel.com is a new source for photos and bios (birthday, height, measurements, blood type, Japanese name) while Warashi is down (#2160). Its photos now carry the javmodel label, and the Scraping Stopped box lists what this run found per site instead of the photos already on disk (#2160)
- Sort By Badge Letters: "N - Missing NMP" listed almost the whole library (18954 of 18982) and "F - Missing Fanart" listed movies whose cards show fanart. The filters now use the same rule as the letters on the card (#2161)
- The cause is fixed too: the library scan, moves, renames and edits no longer forget whether a movie has its NMP, fanart and poster files. One Scan Library brings the existing movies right (#2162)
- Same kind of fixes found in a check: re-scraping an inbox movie with a new DVD-ID no longer moves it out of the inbox; the Chinese/Japanese/English burned-subs filters no longer show old numbers after a Pre-Inbox run; the T/E/D filters read the same subtitle files as the letters on the card (#2163)
- "F - Missing Fanart" listed every inbox movie: the inbox scan, the single-movie rescan and the edit windows set only the NMP flag. They now set fanart and poster too, and the check that guards this now demands all three (#2164)
- Help -> Report a problem and the README now point to a "Coming in the next version" page, so you can see whether a problem you found is already fixed before you report it (#2166/#2167)
- After this update Kuraya runs ONE full library scan at the first start, so every movie information file is read again and the movie flags (NMP, fanart, poster) are right at once. The background sync no longer runs at the same time as a full scan (#2170)
- A picture you set as fanart in the file editor stays fanart: a tall (portrait) picture named -fanart was renamed -poster at the next save because the program judged by its shape. The name now wins (#2171)
- Edit genres (g1-g4): picture-quality words like HD-1080p, HD-720p or 4K are no longer shown as genres and no longer fill a g1-g4 box (#2172)
- Edit several movies: press a DVD-ID in the right column to see that movie's pictures and say which one is the fanart and which is the poster (#2173)
- Actor photos: the "Scraping Stopped" box now lists what the run found per site also when you press Stop yourself (it said "none") (#2174)
- Actor photos: XCITY is a new source for photos and bios (birthday, height, size, blood type); it finds her under either name order (#2175)
- A woman with a photo is no longer shown as "MALE ACTOR" just because another person with the same one-word name (Maki) was once listed as a man (#2175)
- Actor photo window: the list of sources now names every source that is used (javmodel, XCITY and DMM were missing), and their photos get their own coloured label (#2176)
- Actor photo window: names on the photo cards start with a capital letter again (Aihara Reno, not aihara reno) (#2177)
- Actor photos: the scraper remembers which actresses it has already run through the sites and skips them for 3 days, so a second start no longer begins with the same list again. Actresses tried while Warashi was down are tried again when it is back (#2178)
- Actor photos: XCITY's grey "No Image" picture is no longer saved as a photo (#2179)
- Phone remote: the inbox no longer shows every movie as missing subtitles - the subtitle files of each inbox movie are now recorded and sent to the phone (after the first start the app reads the library once more) (#2180)
- Actor photos: the summary at the end of a run now also lists JavModel and XCITY (#2181)
- The phone remote: removed an error at start-up ("Zone mismatch") and moved to the new Android build system (#2153)
- Behind the scenes: 194 unused functions removed, the freeze watchdog names more causes, and the README download sentence follows the release version (#2143/#2147/#2154)

## [2.0.5-beta.6] — 2026-11-03 — fewer freezes, one search rule and look for every search box, fixes found while cleaning up

- Movie Sorter: the Synonyms and Blacklist tabs now say they come ready-made and when you would change them (#2138)
- Searching for several names with a comma (for example two actresses) now works everywhere; names stored with an underscore were not found once a comma was typed (#2139)
- Every search box in Kuraya now follows the same rule: space = all words, comma = any of them. Before, about fifteen boxes (Settings, Movie Sorter, blacklists, the actors view and more) each searched their own way. New Releases' actress search takes several names with a comma (#2140)
- Every search box also looks the same now: same colours in every theme, a clear (x) button as soon as you type, and a short note saying what space and comma do - hover the magnifier for the full explanation (#2141)
- The PC no longer freezes for several seconds when the phone remote refreshes its movie list - the list is now built from what Kuraya already knows instead of looking into every movie folder (#2142)
- The "Clean Cache" toolbar button (the bin with a clock) no longer freezes Kuraya for about 12 seconds - it checks the folders in the background (#2145)
- Pressing play on the phone remote no longer freezes the PC for several seconds when the movie's drive has to wake up (#2146)
- "Remove actor from all files" works again - it could not find the movie files after the folder rename, so nothing was removed (#2148)
- Settings: every API key field has a button that opens the page where you create or change the key (#2149)
- Genre Location Review: the "I understand" box before moving folders can be ticked again - before, Apply never became active when folders had to move (#2155)

## [2.0.5-beta.5] — 2026-11-02 — a thank-you note for new users, lists no longer forgotten at restart, download buttons on the newest version

- The download buttons on the website and in the README pointed to an old version (2.0.5-beta.1); they now point to the newest one (urgent) (#2131)
- The Movie Sorter in the public edition now shows only the sort itself; the maintenance buttons (merge videos, duplicate finder, AI folder suggestions, reload from files) are only in the full edition (#2124)
- The README now also describes the Tube browser (#2125)
- Media Tools > Actor Photos shows "Loading actor photos…" instead of a blank page while it reads your photos (#2126)
- "Scrape new" in Media Tools now always uses this install's own settings, so it no longer looks in an old Kuraya folder and finds 0 movies (#2127)
- Kuraya no longer forgets some lists when it restarts: the Doctor's list of folders it has already checked (so it no longer re-checks every folder at each start), the subtitle lists, and the Pre-Inbox duplicate decisions you had not answered yet (#2128)
- Actor alias notes and the male-actor list are kept in the right folder again; what was saved in the wrong place is merged in, nothing is deleted (#2128)
- New installs now get a short thank-you note after the setup window, with a button to share feedback on GitHub (#2133)

## [2.0.5-beta.4] — 2026-11-01 — security: the scripts Kuraya ships cannot be changed
- (security) Kuraya now checks every script it comes with before it starts it. A script that has been edited, or a different script chosen in Settings, is not started - Kuraya says which file and asks you to install Kuraya again. Online download code is no longer in the public edition's scripts (#2120)
- (security) A security update can no longer be skipped in the update window; it is offered at every start until it is installed (#2120)
- A Caribbeancom file named like 'Caribbean-071525-001-FHD' is now recognised as 071525-001, so the scrapers find it without renaming (a quality tag like FHD or 1080p after the number is ignored) (#2113)
- Every release now checks the app's software packages for security warnings and available updates; 8 packages were updated, 3 are held back on purpose (#2121, #2122)

- Also new since the last public version (2.0.5-beta.1) - details in the 2.0.5-beta.2 and beta.3 sections below:
- The actor photo face check works again (it stopped with an error on names with special letters like ū).
- Merge Videos finds parts in subfolders and parts named "Movie (1)", "Movie (2)" or "Title A / B / C"; a new tick box keeps the original parts, and removed parts go to NMP_Trash instead of being deleted.
- "Recently Added" shows what you just added again, and NMP_Trash is only emptied by age (30 days by default), never by size.
- Pre-Inbox: two files that are parts of one movie open the merge window instead of showing as duplicates.
- Every search tab remembers your searches (click a chip to search again).
- Stop in the Task Console really stops background transcribing; the Rinryu scraper reads Team Rinryu's new website.
- Scraper and Edit window: a "use for others" button for the four folder words, one Save & close button, and the folder each card will really use is shown.
- Settings > Scrapers shows each scraper's website address with copy and open buttons.

## [2.0.5-beta.3] — 2026-11-01 — actor face check works again
- The actor photo face check no longer stops with an error when an actress name has a special letter (like ū); it ran every 2.5 minutes and failed every time. A test now also guards which scrapers the public edition may contain (#2119, #783)

## [2.0.5-beta.2] — 2026-11-01 — one set of link toggles for all New Releases tabs


- Settings > Scraping > Scrapers: every scraper row now shows its website address as text you can mark, with a copy button and an open-in-browser button (#2066b)

- Merge Videos also looks in subfolders (up to 3 levels) and understands names like "The Cane Bet A - …", "B - …", "C - …" (#2112b)
- Merge Videos: new tick box "Keep the original parts" - make only the new joined file. When it is off, the parts are now moved to NMP_Trash instead of being deleted for good (#2112c)
- Merge Videos now also finds parts named like "Movie (1)", "Movie (2)" … (including .rm files). Windows copies of one file ("Movie.mp4" + "Movie (1).mp4") are never offered for merging (#2112)
- "Recently Added" again shows what you just added: a new movie's date added is now the day it enters Kuraya, not the date stored in the downloaded file (which was often years old). Tonight's movies that got an old date were set to today (#2111)
- NMP_Trash is no longer emptied because of its size - only folders older than the days you set (30 by default) are deleted. The size limit could delete today's removed files minutes after they were put there; the "NMP_Trash maximum size" setting is gone (#2110)
- Pre-Inbox: two files that are parts of one movie (XRW-813A + XRW-813B, Part 1/2, CD1/CD2) are no longer shown as duplicates - the usual merge dialog opens by itself so you can join them into one file or keep them together in one folder. It also finds a part that is already in its own folder, and the "one folder" choice now works in the Pre-Inbox (#2108)
- Search history in every search tab: Find Links and Western now remember your searches like the other tabs. A row of chips under the search box - click one to search again, the pencil puts it in the box to change it, x forgets it. Long ID lists show as e.g. "BP-55, DD-202 … (38)", and the tooltip shows the whole list and when you searched it (#2107)
- Transcribe (background): pressing Stop in the Task Console now really stops. The movie being transcribed finishes, but no new movie starts afterwards - freshly scraped movies used to restart it a few seconds later (#2100)
- Rinryu scraper: Team Rinryu rebuilt their website and the old shop it read from is down. The scraper now reads the new site first (exact DVD-ID match, title, story and cover) and only falls back to the old shop (#2098)
- Scraper: a new "use for others" button next to the four folder words (g1-g4). It opens a list of the other movies in the scrape; you tick only the ones that should get the same words (none are ticked at the start) (#2097)
- Edit window: under each movie you now see the folder the card will really use, and a g1-g4 box turns red when the sorting rules will not use your word (with the reason, e.g. "Human-Toilet is a g2 word, not g3") or orange when it is sorted under its agreed spelling (#2096)
- Edit window: one Save & close button now saves the title, genres, maker, series and director together. Closing with unsaved changes asks first. When the selected movies have different makers (or series, director), each current value is shown as a button - click it to use it for all of them. Each movie row in the genres has a new button that copies its four words to the other movies (#2095)
- New Releases and all searches now use one site choice. Pick the sites once and every tab follows; the choice is remembered when you restart. Upgrades is its own tab now, and Flagged is a small switch next to the sites (#2094)
- Turning burned-in subtitles into soft subtitles now keeps running when you close the window. It shows in the Task Console with Pause, Resume and Stop (#2089)
- Android remote: Setup can now open Windows Firewall for the remote on your home network, so "Find my PC" works at once. Already installed? Settings > Network > the shield button does the same (#2086)
- Duplicate-picture finder: files you remove are now moved to NMP_Trash instead of being deleted for good, so a wrong tick can be undone (#2085)
- Actress photos: an actress Warashi does not know now costs 8 seconds instead of 20 (#2085)
- Smaller app: three packages that were never used are removed (video_player, synchronized, cupertino_icons) (#2084)
- New setting 'Keep the PC awake while Kuraya runs' (on by default): Windows does not put the PC to sleep while Kuraya is open, so the Android remote can always stream, also away from home. The screen can still turn off (#2082)
- Translation dictionary cleaned: every Japanese word now has one English translation, the most specific one (95 words changed, for example 輪姦 is "Gang Rape" again instead of "Gang") (#2081)
- Fixed: the Subtitle delay slider in the Tube player now really moves the subtitles, and it is remembered (#2079)
- Fixed: the New Releases taste filter switch is remembered after a restart (#2079)
- Fixed: scraper priority is used everywhere, also for scrapers whose priority was never changed (#2078)
- Fixed: Undo and a few background jobs now report a failure instead of stopping silently (#2080)
- Settings: about 60 settings that could only be changed by editing a file are now in Settings and can be found with the search (for example NMP_Trash size, the local AI models, the subtitle translator, automatic jobs and tool paths). The search also finds advanced settings now (#2077)
- Settings > Network shows whether the Android remote can be used away from home: Tailscale running (with the address to use), installed but not connected, or not installed with a download link (#2076)
- Android remote: new option 'Use away from home (Tailscale)'. With the free Tailscale app on the PC and the phone, the remote also works outside your home; at home it keeps using the Wi-Fi, away it switches by itself. Off by default (#2074)

## [2.0.5-beta.1] — 2026-10-24

- In short: every long job in the Task Console can be paused, resumed and stopped; every page, dialog and button follows the chosen theme; text in windows can be marked and copied; the video converter keeps its originals in NMP_Trash and leaves its end result on screen; the scraper shows the whole cover; many Upgrades, subtitle and Pre-Inbox fixes. Everything is listed below.

- New: **Kuraya Remote for Windows** - the same remote as on Android, for a laptop (unzip and start Kuraya_Remote.exe). Both remotes now start without a default PC address, and the remote's file browser uses the address you entered instead of a fixed one

- Actor photos & bios: Stop now always stops the job, also when the download of one actor hangs. A job that makes no progress for 20 minutes is stopped by itself and the remaining actors carry on (#2073)
- Video converter: the original file is now moved to NMP_Trash (a dated folder on the same drive) after it has been replaced by the smaller version, instead of being deleted for good (#2072)
- Video converter: when a run finishes, the result (how many were converted, skipped, failed and how much space was saved) now stays on screen until you close it. A later automatic run can no longer wipe it (#2071)
- Scraper: the cover preview in the left panel now fits the picture, so a full DVD cover is shown whole. The Play button is a small chip on the picture instead of its own row (#2069, #2070)
- Each scraper now has a link to its website, in the scraper list before scraping and in Settings, so you can open the site in your browser when its tab has disappeared or the site wants a check (#2066).
- Pre-Inbox: a movie whose title the content filter excludes from subtitles no longer gets stuck in the Pre-Inbox; it moves on to the Inbox without a subtitle (#2065b).
- Guide and README: a yes/no comparison of the Pre-Inbox and putting files straight into the Inbox, and why the Pre-Inbox is worth using. Corrected: the Pre-Inbox no longer makes the subtitle before the movie moves on (it is made in the background in the Inbox), and it checks whether this file is censored, not whether an uncensored version exists (#2065).
- Pre-Inbox: the middle panel now follows the movie that is being worked on, also after a loose file was moved into its own folder or when the movie arrived after the window was opened (#2064).
- Combine (burn subtitles from a hardsub copy into the uncensored copy) is now safe: it checks for free space first, keeps the original library video on the same drive (fast, no big copy), puts everything back and tells you if a step fails, and sends replaced files to the trash folder instead of deleting them (#2063).
- Fixed: exporting series paths to CSV no longer crashes when the file is open in Excel (it says so instead); a locked temporary file no longer stops a whole video-conversion run; Stop in the movie scraper no longer throws when its stop file cannot be written (#2062).
- Themes: all of Flutter's own buttons, dialogs, menus, input fields, chips, tabs and switches now follow the chosen theme in one consistent style (flex_color_scheme). Fixed: the right-click menu stayed dark in Picasa Light, so its text could not be read (#2061).
- Themes are now easy to add or change: every colour of a theme (pages, panels, text, buttons, movie cards, toolbar) lives in one list, and a new theme shows up in the theme picker and Settings automatically (#2060).
- Themes, step 1: the right-click menus and their dialogs (rename, move, delete confirmation, multi-part files) now follow the chosen theme instead of fixed colours (#2059).
- Every job in the Task Console can now be paused and resumed, not only stopped: series move, sort to V2, folder move, genre rename, long-path fix, background translation, repair scan, short titles, loose movies to Pre-Inbox and actor photo top-up. Pause always waits until the current movie is finished (#2058).
- Transcribe + Translate batches and 'Bake translations' over the whole library can now be paused, resumed and stopped from the Task Console (#2057).
- Fixed: Stop in the Task Console now stops a Transcribe + Translate batch. The batch has its own card; Stop lets the current movie finish and then ends the batch (#2056).
- Every bulk job (right-click on several movies, bulk scraping) now runs in alphabetical ID order, with numbers in natural order (ABP-2 before ABP-10) (#2055).
- Subtitle content filter: the 'transcribe then translate' path now checks the movie's genres and series too, not only the file name, so every path follows the same rule (#2054).
- Local subtitle translation now prefers gemma4:12b (about twice as fast, same quality and wording in tests); the previous Gemma 4 model is used when it is not installed (#2053).
- Text in dialogs and windows can now be marked with the mouse and copied (Ctrl+C), like in any Windows program. The movie grid and the very large result windows are left out on purpose (an app-wide selection froze the app) (#2052).
- Movie Details: the texts (title, ID, actress names, rows) can now be selected with the mouse and copied (#2051).
- The subtitle fit check now covers the whole library (not only uncensored) and keeps running in the background: a movie whose folder changes (new video or subtitle) is checked again a few minutes later (#2050).
- New right-click entry for several movies: 'Subtitle does not fit - make a new one'. The old subtitle files are set aside (renamed .misfit, not deleted) and a new subtitle is made from the movie's own sound. Downloaded or extracted English subtitles are never touched (#2049).
- Fixed: Start in the actor photo scraper closed its window at once (it looked for the actor list in an old cache folder). Background actor photos are now also saved in the real cache folder (#2048).
- Fixed: after replacing a movie with an uncensored copy, the movie could lose its UNCENSORED banner a few seconds later, because a background update wrote back an old copy of the movie info. It now checks that the file did not change in the meantime (#2047).
- New one-time background check of uncensored movies: does the English subtitle still fit the video? Movies where the subtitle ends after the video, or before 70 % of it, show under the filter 'S - Subtitle may not fit (uncensored)'. Nothing is changed automatically (#2046).
- Replace keeping the library name: the old movie's subtitle is now checked against the new video. Same length keeps it, a shifted start is retimed, a different cut parks it as .old so a fresh one is made (#2045).
- Uncensored scrape: when the normal sites have nothing, it now also checks JavGuru MR, JavLibrary, MissAV and Sukebei, the same way as the favorites check in Upgrades, so it no longer reports 'no results' for movies that are findable there (#2043).
- Uncensored search: a movie searched without finding anything is searched again after 7 days (new releases and links appear); movies where one was found stay marked as searched (#2042).
- Downloads: when fetching links for an uncensored copy, JavGuru is now tried first (its MR posts have Rapidgator links), then MissAV, then JavLibrary (#2041).
- Upgrades: movies that arrived after the last full load (for example just moved into the Inbox) now count as owned and censored right away, so a favorite you just added is included in the favorites check (#2040).
- Upgrades: a MissAV page only counts as an uncensored copy when the movie ID is in the page's title; before, MissAV's "not found" page (which also contains the ID) produced false finds such as the Chinese spanking videos (#2039). Press Reset on the Upgrades tab to clear earlier false finds.

- Upgrades, Favorites only: a movie that was already on screen is now recognised when it is found again (before, the search carried on to the next source), and every checked favorite writes one log line saying where it was found or that nothing was found (#2038).

- Upgrades, Favorites only: the limit now counts the favorites checked in this run; before, the 48 upgrades already on screen used it up and the search stopped after about 28 favorites (#2037).

- Upgrades, Favorites only: JavLibrary is checked too - after the two JavGuru sections and before MissAV - for uncensored / MR RapidGator links that users post in its comments (#2036).

- Upgrades, Favorites only: JavGuru is searched inside its sections - first "Decensored (MR)", then "English subbed" (#2035).

- Upgrades, Favorites only: every favorite is now checked by itself, in this order: JavGuru MR section, JavGuru Subs section, MissAV, Sukebei - stopping at the first find. JavGuru first because it always has the download link. When JavGuru refuses Kuraya's own request, its search page is read through the browser (#2034).

- Browser extension 1.7.20: a normal page that only carries Cloudflare's background script is no longer taken for a "verify you are human" page (MissAV list page 3 was thrown away every time) (#2033).

- Upgrades: JavGuru answers "too many requests" to the app's own request but works fine in the browser, so its list pages are now fetched through the browser when that happens (#2032).

- Upgrades: with "RG only" on, SexTB (Nitroflare only) is skipped in the upgrade search too (#2031).

- Upgrades search no longer gives up on a busy or blocked site: JavGuru "too many requests" and server errors are retried after 20 s, 60 s and 120 s (or the wait the site asks for), MissAV and SexTB pages behind Cloudflare are retried twice with a longer wait; the status line counts down the wait and Cancel still works (#2030).

- Upgrades: when a source could not be checked (JavGuru busy with "too many requests", MissAV timing out behind Cloudflare, SexTB errors), the result line now says so, e.g. "NOT checked this time: JavGuru (too many requests), MissAV (timed out) - try again later" (#2029).

- The Sukebei upgrade search now accepts exactly the same uncensored markers as Kuraya's filename list (MR, Reducing Mosaic, uncensored, leak, 無修正, 破壊 …), from one shared list, and checks only the torrent's name (#2028).

- "-MR" and "Reducing Mosaic" count as uncensored in one shared rule, protected by an automatic check so it cannot be changed by mistake again (#2027).

- Fixed: the one-time subtitle index pass of the previous build rebuilt each movie without its "has NMP / fanart / poster" flags, so cards showed the NMP as missing. The pass now keeps the flags, runs again once (about 3 minutes after start, when nothing else is busy) and restores them from each movie folder (#2025).

- Sukebei search for uncensored versions: "[Reducing Mosaic]" (MR) torrents are offered again; they count as uncensored in this library, as before (#2026, undoes #2024).

- Upgrades tab: a live countdown above the controls, for example "300 favorites can be upgraded · checked 120 · found 5 · not found 115 · 180 left to check" (#2023).

- Upgrades tab: one plain sentence above the controls says what is being checked (favorites or all movies), how many can be upgraded and how many upgrades were found; the progress counter now counts inside that choice (not all 18,637 movies); and the same movie no longer shows as two Sukebei cards (#2022).

- New Releases, Upgrades tab: a "Favorites only" switch next to the limit. It shows only your favorites in the list at once (the other found upgrades stay saved) and makes the next search check only your favorites (#2021).

- Subtitles made by the local model are named .Gemma4.EN.srt; existing .DeepSeek.EN.srt files keep their name, and both count as the finished English subtitle everywhere. If DeepSeek has no key or its balance runs out, the movie is translated locally instead of getting no subtitle (#2020).

- The library cache now stores each movie's subtitle names (before, about 98 % of movies looked like they had no subtitle to the filters and the Task Console counts). New scans store them, and a one-time background pass fills the existing movies when nothing else is busy (#2019).

- The subtitle line in the Task Console now names the queue it is checking (Inbox or library) and always shows both queues, for example "Inbox 0 · Library 18,546 left", so the Inbox no longer looks forgotten (#2018).

- "Open in Subtitle Edit" now uses the Subtitle Edit 5 portable folder in the Kuraya tools folder by default (#2017).

- czkawka (duplicate and broken-file finder) now lives in the Kuraya tools folder like the other tools, so it finds FFmpeg next to it; the default path is {tools}\czkawka_cli.exe (#2016).

- The public edition translates subtitles with local AI (Ollama, Gemma 4 when installed) and no longer has any DeepSeek setting; the guide, README and website say so (#2015).

- Subtitle translation keeps using DeepSeek until the account balance is gone: a timeout or network error is retried (5 s, 15 s, 40 s) instead of switching to the local model; only an empty balance, a missing key or three failed retries use the local model (#2014).

- When DeepSeek is off or fails, the local translation (now Gemma 4) uses the same intimate style: kissing, licking and breathing sounds become natural English sound words, with a glossary taken from the real translations (#2013).

- The local AI model is now Qwen 3.5 (9B): faster and smaller than the old Qwen 3 14B, and it follows the answer format better in the genre test (#2011).

- Right-click menu: hover a group (Names & Info, Get Info, Flags ...) and its functions open at the side at once, no click needed (#2010).

- Add to Series now also sets the movie's series name and updates the library list at once, so the series viewer shows it straight away (#2008).

- Add to Series is now also in the right-click menu for several selected movies, and does everything in one step: series name, genres, and moving each folder to its new place (never the old Level1/Level2/Level3 layout) (#2007, #2009).

- The browser extension no longer opens a second empty window when two sources start at the same moment, closes the blank start page of its window, and removes leftover empty scraper windows (extension 1.7.19) (#2006).

- The browser extension no longer leaves old scraper windows and pages behind: every page it opens is marked, and any marked page that is not the one tab for its source is closed, in every window. Pages you open yourself are never touched (extension 1.7.18) (#2005).

- Actress photos now come from more than one source automatically: in the background, in small batches and only when nothing else is busy, Kuraya checks JavDatabase, DMM and SexTB for actresses whose photos all came from one source and adds new photos next to the old ones without removing anything. Every new photo records which site it came from, and the repeated source names in the labels are fixed (#2004).

- In the scrape window, the sort-folder and genre pickers are greyed out until the scrape of that movie is done (#2003).

- The Pre-Inbox now recognises every video type Kuraya supports (for example .flv, .ts, .mpg, .webm); before, files like MLDO-044.flv were ignored (#2002).

- The README, the guide and the website now say clearly that every movie needs its DVD-ID in the file name, and that files with a normal text name are not recognised (#2000).

- Helper programs (the subtitle watcher, OCR, transcription, repair checks) now close together with Kuraya even when it is stopped abruptly, so no PowerShell windows are left running (#1999).

- The right-click menu is regrouped by purpose: Names & Info, Get Info (Scrape), Subtitles, Flags, Move & Sort, Downloads & Upgrades, Video & Repair and a new Whole Library group; Find Replacement (No Sound) now sits under Downloads & Upgrades (#1997).

- New right-click entry "Find Uncensored - choose movies": search your favorites, what the grid shows, or the whole library, and skip movies that already have an uncensored version (#1996).

- With Rapidgator-only on, SexTB and EroAsia (which only have Nitroflare) are no longer searched at all (#1995).

- Find Replacement (No Sound) now searches every source the app knows (it was missing SexTB and EroAsia) and its status text names them all (#1994).

- Find Replacement (No Sound) is now also available when several movies are selected; it goes through them one at a time and you can stop at any point (#1993).

- Right-clicking several movies now also offers Repair Video, Tag for Ad-Removal and Unlock Genres for all of them at once (#1992).

- Sorted folders no longer repeat the same genre twice in one path, no longer get a performer name glued to a genre (Slut-Yui, Married-Woman-Mio), and no longer use generic words like Actor / Actress as genre folders (#1991).

- The repair scan now also checks that each movie's length fits its file size, so files with a wrong length in the header are sent to repair before they are compressed (#1990).

- The repair scan now only checks that each movie can start (a quick header check) instead of decoding every movie fully, so it finishes in minutes instead of many hours (#1989).

- The repair scan now shows an estimated percentage and time left in the Task Console (#1988).

- Stopping the repair scan now also stops the video checkers it started, so nothing keeps running in the background (#1987).

- The repair scan (broken videos) can now be paused and resumed from the Task Console, and shows how long it has been running (#1986).

- The converter now also waits for the broken-video scan to finish, then for all the repairs it finds, before it compresses or remuxes anything (#1985).

- The converter (compressing and remuxing) now always waits for the video repair to finish first, and starts the repair itself when files are waiting for it (#1984).

- The converter window no longer starts a new movie on the previous movie's full green bar (#1983).

- R18.dev now really counts with the priority you set (it was treated as last, so its title was never picked first); the automatic title/field pick now knows every scraper in the priority list (#1982).

- The browser helper no longer keeps a tab open on SexTB, so its ads stop opening new pages; SexTB is read without a browser tab instead. Reload the extension (version 1.7.17) (#1981).

- Fixed a rare loss of a movie's info file when two things updated the same folder at the same moment (for example while converting many fanarts to posters) (#1980).

- Poster view: a movie that has its poster file but no poster tag in its info file no longer shows the red NEEDS SCRAPING tile; the card now finds the poster the same way the green P badge does (#1979).

- The movie grid no longer freezes for 10+ seconds: the Folder dropdown listed every folder of the library (about 21,000); it now shows the 300 biggest makers, and deeper folders are reached through "show this maker's catalogue" (#1978).

- Changes made while Kuraya was closed are picked up quietly a few minutes after start by checking folder times, instead of reading through the drives (#1975).

- The background health check no longer goes through the whole library over and over: it does one full check a day and otherwise only checks folders that changed, so the drives can rest (#1974).

- The app no longer freezes when the subtitle work starts: finding movies that still need an English translation now uses the library cache instead of reading every subtitle file on all drives (#1973).

- Actress photo search also reads the "Alias" line of her JAV-GURU page, so a woman who works under several names gets her photos found under all of them (#1963).

- The Android remote now shows the actress photo you picked as the main one, not just the first photo found (#1968).

- In Actor Details "Blood Type:" now stays on one line (#1967).

- On the Android remote, a male actor without a photo now shows a grey picture saying "MALE ACTOR" instead of an empty person icon (#1966).

- In the scraping window every actress photo now shows the site it came from, and male actors (listed by JAV-GURU under "Actor") get a big blue "MALE ACTOR" line and no photo search (#1964, #1965).

- Actress photo search now also looks for the second name JavLibrary lists in brackets, for example "Aida Asuka (Takashima Yuika)", so actresses who work under two names get their photos (#1963).


- Scraping now also makes the poster: after you press Apply, Kuraya cuts the poster from the fanart you chose, in the background like the actress photos. A newly chosen fanart replaces the old poster (#1960).
- The program icon now fills its square in the taskbar like other apps (#1959).

- Scan Library now notices movie files that lie loose in a library folder (Kuraya only reads movies that are in their own folder). It lists them and offers to move the ones with a DVD-ID in the name to the Pre-Inbox, where they are checked, scraped, renamed and filed as usual. Files without a DVD-ID stay where they are. Nothing is overwritten (#1958).
- A file name with a website glued in front with "@" (like hhd800.com@IPX-177.mp4) now gives the right DVD-ID (IPX-177) instead of the site name (#1958).

## [2.0.4-beta.1] — 2026-10-18 — face-checked actor photos, no more freezes in the scraper and Refill Missing, black theme

- Also in this release: everything from the test versions 2.0.3-beta.5 to 2.0.3-beta.10 (fewer hiccups while subtitles are queued, smoother remote streaming, you choose how much videos are compressed, do not download what you deleted before, less freezing while the video converter scans, the scraper window no longer holds back the mouse).

- Scraper priority is now one small panel with everything visible; drag to reorder, so a number can only be used by one scraper (#1956).

- When Pre-Inbox is finished it just closes; it no longer opens the scraping window by itself (#1955).

- The app no longer walks all drives once a day to double-check owned movies; it trusts the cache and the folder watcher (#1954).

- Deleting a movie now first stops any transcription, translation or conversion working on it, then deletes (#1953).

- A movie whose file name contains an "&" (stored as &amp; in the info file) no longer shows NEEDS SCRAPING by mistake. (#1949)
- Right-click → Edit → "Check & Fix Names + Info to Standard" is back: checks and fixes the folder and file names, the subtitle names and the info file of the selected movies against all the rules, and asks before renaming. (#1947). It now also checks the content of the info file (.nmp) and lists what is wrong before it rewrites it: junk in the title, missing year or maker, more than 6 genres, blacklisted genres, not-allowed actor names, a wrong DVD-ID, old tags
- "Move by amount" (green button in the toolbar): choose how many GB or movies to move and where from (the whole view or one drive); Kuraya selects them from the top of the grid and asks for the destination. No need to select first. (#1943)
- Selection limit: a new toolbar button lets you set, BEFORE you select, the most movies or the most GB you can select; selecting (click, Shift-click, Select all) stops at the limit. Handy for moving a set amount between drives. (#1942)
- Moving several movies to another folder or drive now asks how much: all of them, only the first N movies, or up to a number of GB. (#1941)
- New Releases: movies you tick in one tab are kept when you go to another tab (New, Upgrades, Keywords, Similar, Actress ...); the selections are merged, not thrown away. (#1939)
- minnano-av.com (the Japanese actress database) is now a standard actor source: aliases (stage names), birth date and Japanese name are saved per actress, and two names with the same minnano-av id are noted as one woman. (#1938)
- Less drive reading: the actor photo list is rebuilt only when the photo folder really changed, and the folder watcher now tells the background subtitle scan and the photo list when something really changed, so unchanged folders are never read again; the actor list refresh is limited to every 5 minutes. This removes the spinning-mouse stalls. (#1934, #1935)
- Face check now also catches the same photo saved twice at a different size or with a white border (20 more found in the first run). (#1933)
- A photo that shows another actress's face (a good photo under the wrong name) is moved to the right actress instead of being thrown out, when the face match is strong. (#1931)
- Photos that arrive outside a normal batch (r18.dev) are face-checked too, so duplicates and wrong-person photos no longer linger. (#1930); during a long photo fetch the face check also runs every ~2.5 minutes
- r18.dev is now a standard actor source: for every scraped movie, its actresses get their r18 id, Japanese name and (when missing) a photo; two names with the same r18 id are noted as the same woman. (#1929)
- Face check also joins photos of the same actress saved under two spellings (e.g. Ruri Saijo and Saijou Ruri) under one name, only when the faces agree; the other name becomes an alias. (#1927)
- Actor names that differ only in how a long vowel is written (Saijo / Saijou / Saijoh) now count as the same actress, so their photos sit in one group. (#1927)
- Closing the scraper window with X (or Esc) now forgets the scrape. "Resume" only appears after you press Stop or Minimize, or if Kuraya crashed. (#1902)
- A red "No" cross next to the Resume button (toolbar and floating button) drops the paused scrape for good. (#1902)
- The scraper no longer reads its genre files (about 0.9 MB) while drawing, which could hold the mouse back for a few seconds; they load in the background when it opens. (#1904)
- The scraper no longer loads the whole movie database from disk when it opens or checks 'already in library' - it uses the list already in memory (this was the multi-second stall). (#1905)
- Actor photos are fetched while you scrape: the actors of the movie on screen go first, and their photos appear in the scraper within a minute or so. (#1906)
- Video search "Add screenshot": works again, and pastes a screenshot from the clipboard (Win+Shift+S) first. (#1907)
- Video search by screenshot now works with only a screenshot (it did nothing when the description box was empty), and it reads the on-screen text to build search terms. (#1908)
- Video search by screenshot now searches the sites with the actress name plus an English title keyword (like "Tamaki Mai widow"), then widens if nothing is found - the way a Google search finds it. (#1909)
- Fixed a total freeze (5+ minutes, "Not Responding") that could hit while scraping: when background actor photos finished, Kuraya re-read the whole actors folder once per actor. It now refreshes the photo list in the background and reads the folder at most once. (#1913)
- The Kuraya icon and logo now have a pure black background, edge to edge, so no square edge shows on a black desktop or taskbar. (#1914)
- Dark theme: the page background is now pure black, matching the logo; panels and the toolbar stay slightly lighter. (#1915)
- The old "Dark" theme is removed; Picasa Dark (now black) is the dark theme and the default. Anyone who had "Dark" gets Picasa Dark. (#1916)
- The "Professional" theme is removed as well; it also opens as Picasa Dark. Two themes are left: Picasa Dark and Picasa Light. (#1917)
- Remote (tablet) playback: lighter picture filters so the tablet no longer drops frames, and the PC sends the video in smaller, steadier pieces in smooth mode. Needs the new remote app on the tablet. (#1919)
- Refill Missing: for kinky movies (BDSM, femdom, bondage...) Rinryu is the first priority and its title, series, actors and genres are never overwritten; other sources only fill what Rinryu left empty. Also fixed a crash for movies whose stored actors/genres were saved in the longer form. (#1921, #1922)
- Movies in the known Rinryu series (Doris, Livestock Candidate Club, Livestock Chair Way, Meat Toilet Way, Perverted Torture Princess, Project Zero (Next), Pure Gold, Tongue Doll Way, Tsumikisha, Yapoo's Market (Venus)) always get Rinryu first. (#1922)
- Fixed the 3-minute freeze after Refill Missing: it started the old automatic genre sort over the whole library (and could move folders). That automatic step is now off; sorting only happens when you start it in Movie Sorter. (#1923)
- Removed the old "Auto-Sort Movies" entry from the tray menu; it used the old sorter and could undo the new folder layout. (#1924)
- Checked every other mover: right-click "Move to genre folder" now moves into the new layout (Maker, then genre folders) like the Movie Sorter; the old automatic fanart sorter can no longer move movies. (#1925)
- Actor photos are now checked by FACE: duplicates, covers and photos of the wrong person are moved out (reversible) and the same check runs after every automatic photo fetch. (#1926)
- Picasa Dark theme (the one most people use) is now black too: pages pure black, panels near-black, on every screen and dialog. The Kuraya logo shows in colour on black, empty parts of the page and fades out over covers and text. (#1918) (#1915)
- Actor photos that were the same picture for several different actresses are moved out of the cache (reversible); the scraper fetches proper ones. (#1903)

**Also since the last public test version (2.0.3-beta.4):**

- The scraper window used to read ~26,000 actor photo files in one go while drawing, so mouse and keyboard stalled 3–6 seconds. The photo list is now built in the background; the small round photos appear a moment later. (#1900)
- The background subtitle-watcher PowerShell now closes when Kuraya exits (all other PowerShell helpers were already tracked). (#1901)
- Kuraya froze for seconds while the video converter went through thousands of
- Movies you downloaded and then deleted on purpose now carry a red label
- Settings → Media → **Video compression**: choose *smallest* (480p), *balanced*
- Streaming to the Android remote stuttered: the PC blew a 540p movie up to
- The mouse froze for several seconds again and again while the subtitle
- Actress photos: the same picture could be saved under many actresses with
- The guide and the website now describe Edit Everything, series renaming,

## [2.0.3-beta.10] — 2026-10-14 — scraper window no longer holds back the mouse

- The scraper window used to read ~26,000 actor photo files in one go while drawing, so mouse and keyboard stalled 3–6 seconds. The photo list is now built in the background; the small round photos appear a moment later. (#1900)
- The background subtitle-watcher PowerShell now closes when Kuraya exits (all other PowerShell helpers were already tracked). (#1901)

## [2.0.3-beta.9] — 2026-10-14 — less freezing while the video converter scans

### Fixed

- Kuraya froze for seconds while the video converter went through thousands of
  files that were already handled: it checked the disk for every single file on
  the main thread and wrote one log line per file. It now knows from one scan
  which files need attention and writes a short progress line instead. (#1899)

## [2.0.3-beta.8] — 2026-10-14 — do not download what you deleted before

### Added

- Movies you downloaded and then deleted on purpose now carry a red label
  "DELETED BEFORE" on their card in New Releases (all tabs incl. Keywords), in
  the Series Browser and in the "Multiple Movies Found" window. When you
  download several movies at once, those are skipped; Kuraya asks once if you
  want to download them anyway. (#1898)

## [2.0.3-beta.7] — 2026-10-14 — you choose how much videos are compressed

### Added

- Settings → Media → **Video compression**: choose *smallest* (480p), *balanced*
  (540p, the default and the same as before), *best* (720p) or *custom*
  (your own resolution and a quality number). The converter still only runs
  when you start it and never makes a file bigger. (#1897)

## [2.0.3-beta.6] — 2026-10-14 — smoother remote streaming

### Fixed

- Streaming to the Android remote stuttered: the PC blew a 540p movie up to
  1080p before sending it over WiFi (about 4 times the data for no better
  picture). It now never scales above the original height. (#1896)

## [2.0.3-beta.5] — 2026-10-14 — fewer hiccups while subtitles are queued

### Fixed

- The mouse froze for several seconds again and again while the subtitle
  worker checked the library: it re-read and re-checked the same unchanged
  subtitle files on every pass. It now remembers each folder and only checks
  again when something in that folder changed. (#1893)
- Actress photos: the same picture could be saved under many actresses with
  the same first name (one photo under up to 84 names). 2,348 wrong photos
  were set aside, and a new check refuses a picture that already belongs to
  a different actress. (#1894)

### Added

- The guide and the website now describe Edit Everything, series renaming,
  the Series Browser, automatic actress photos, and have a page listing every
  button by screen. (#1895)

## [2.0.3-beta.4] — 2026-10-13 — the new logo, everywhere

### Changed

- New logo: the original dancer with her whole body (hair, hands, feet and the
  pole), in front of the red sun. Used for the program icon, the taskbar and
  tray icon and the About box. (#1915)
- The logo now shows faintly behind every page and every dialog, so Kuraya is
  recognisable everywhere. In the light theme the square turns white and the
  dancer black; the red sun stays. (#1915)

## [2.0.3-beta.3] — 2026-10-13 — About Kuraya

### Added

- Help → **About Kuraya**: version and date, which edition you have, the
  project page, and the list of open-source licenses Kuraya uses. (#1914)

## [2.0.3-beta.2] — 2026-10-13 — update reminder on the Help button

### Added

- When a newer version is ready, the Help button shows a green dot and its menu
  says "Install Kuraya <version>", also after you chose "Later". Choosing
  "Skip this version" removes the dot. (#1913)

### Changed

- The project page's comparison table is grouped and tidier, and no longer
  lists the Tube browser, which the public edition does not contain.

## [2.0.3-beta.1] — 2026-10-13 — safer deleting, better actors, help on every button

The public test release that collects everything from the 2.0.2 betas.

### Safer

- Right-clicking a movie that is not selected now acts on that movie only, like
  Windows Explorer (hold Ctrl to add it to a selection). A selection left over
  from an earlier job can no longer ride along into "Delete Permanently".
  After a right-click job on several movies they are deselected. (#1910)
- The delete question lists every movie, shows the count in big red letters and
  makes "Cancel - keep them" the big, pre-selected button. (#1910)

### Actors

- The scraper shows each actor as a card with ALL her photos; click one to make
  it the photo used everywhere. (#1903)
- Male actors that only some sites list (they show the whole cast) are hidden,
  with a line to bring one back with a click. The same rule is used by Metadata
  Backfill. (#1903, #1904, #1911)
- One entry per actress whatever the spelling ("Haruka Kitagawa" /
  "Kitagawa Haruka" / one word), in the scraper, Movie Details and the actor
  list. (#1902, #1908)
- Each actor card shows her bio (born, height, measurements, cup) and whether
  the name was already in the file or just came from the scrape, plus how many
  other movies of yours she is in. (#1906, #1909)
- Photos and bios of a scraped cast are fetched in the background; the actor
  list picks up new actresses and new photos by itself. (#1899, #1906, #1911)
- In a bulk scrape, names you type in stay with their own movie. (#1907)

### Everything else

- Every button, switch and menu entry explains itself when you hover it.
  (#1891-#1898)
- Less drive work at start-up. (#1901)
- The scraper's Play button and photo boxes no longer overflow. (#1904)
- The freeze detector also notices when the window stops reacting. (#1905)

### Also in this release (from the 2.0.2 betas)

- **Edit Everything…** (right-click) is the one editor for title, genres
  g1–g4, series, studio and director; changing a series asks whether to change
  only this movie or the whole series. Edit Genres g1–g4 is back in the menu.
- The right-click menu is grouped (Play, Open Folder, Movie …), every entry
  explains itself, "Flag for Review" is now called **Mismatch**, and items that
  did nothing are gone.
- Series Browser merges all sites, no "choose a source" step; the series name
  you pick in the scraper is the one saved.
- Scraper: picking the right movie from "Multiple Movies Found" works the
  first time.
- Subtitles: speech-to-text really runs again (it was skipped and "finished"
  in a second), and a site's uniform tag alone no longer blocks subtitles.
- Actor photos: no more photos of a different actress with the same first
  name; a run no longer restarts from an old resume point.
- Calmer start-up (less drive work), no more hangs while the Task Console runs
  on Auto, and no freeze when you come back to the window.
- Clicking the taskbar icon shows the running Kuraya instead of starting a
  second one; the tray icon no longer leaves a ghost after a restart.
- Recent searches: newest on top, no half-typed entries.
- Duplicates-folder movies show with their fanart; the Android remote finds the
  PC by itself (no IP address to type).
- Installing a new version removes the old program files first, and Kuraya
  finds its own scripts next to Kuraya.exe.
- The public edition contains nothing from the developer's own setup.

## [2.0.2-beta.23] — 2026-10-13 — backfill filters men, actor list gets new photos

### Fixed

- Metadata Backfill now uses the same actor rule as the scraper: one entry per
  actress whatever the spelling, and names that only MissAV/JavTrailers/
  JavLibrary list (they list men too) are left out. (#1911)
- The actor list shows new photos as soon as the background photo search
  finishes a batch, instead of a grey box until the next start. (#1911)

## [2.0.2-beta.22] — 2026-10-13 — no more deleting movies you did not mean to

### Fixed

- Right-clicking a movie that is not selected now selects ONLY that movie (hold
  Ctrl to add it to the selection instead), like Windows Explorer. Before, it
  was ADDED to whatever was still selected from an earlier job, so "Delete
  Permanently" also hit those movies. (#1910)
- After a right-click action on several movies finishes, they are deselected.
  (#1910)
- The bulk delete question lists EVERY movie (not the first 5), shows the count
  in big red letters, and "Cancel - keep them" is the big button. (#1910)

## [2.0.2-beta.21] — 2026-10-12 — room for all actors, and where each came from

### Changed

- The scraper's actor box grows with the number of actors instead of cutting
  them off at a fixed height. (#1909)
- Each actor card says whether the name was already in the movie's file or
  just came from the scrape (or was typed by you), and in how many other
  movies of your library she is. (#1909)

## [2.0.2-beta.20] — 2026-10-12 — actor photos in Movie Details

### Fixed

- Movie Details and the actor list now find an actor's photos whatever the
  spelling of the name (reversed, or written as one word), like the scraper
  already did. Kitagawa Haruka had photos in the scraper but a grey box in
  Movie Details. (#1908)

## [2.0.2-beta.19] — 2026-10-12 — actors per movie in a bulk scrape

### Fixed

- Scraping several movies at once: actor names you type in by hand now go to
  THAT movie only. Before, every movie in the batch got the typed names of the
  movie on screen when you pressed Apply. (#1907)
- Genres and actors typed on the movie on screen are no longer lost when you
  press Apply without first going to another movie. (#1907)

## [2.0.2-beta.18] — 2026-10-12 — actor bios in the scraper

### Added

- The scraper shows each actor's bio under the photos (born, height,
  measurements, cup); hover it for the whole bio. "No bio yet" when the
  background search has not found one. (#1906)

### Fixed

- A newly scraped actress now shows up in the actor list about 10 seconds
  after the scrape is applied, not only after the next start. (#1906)
- The "hidden" line names JavLibrary too. (#1906)

## [2.0.2-beta.17] — 2026-10-12 — freeze detector sees the window too

### Changed

- The freeze detector now also notices when the WINDOW stops reacting (mouse,
  keyboard, drawing) while the program itself keeps working, and writes what
  was running at that moment to `Logs\reports\freeze_watchdog.txt`. (#1905)

## [2.0.2-beta.16] — 2026-10-12 — scraper layout fixes

### Fixed

- The Play button no longer overflows: icon, PLAY VIDEO and the file name now
  sit on one line. (#1904)
- The grey "no photo" box no longer overflows; it shows a short reason and the
  full reason when you hover it. Actor photos are bigger. (#1904)
- Male actors that JavLibrary lists (it shows the whole cast, not only
  actresses) are now hidden too, and a stray "×" is removed from scraped names
  ("Kita Kouji×"). (#1904)

## [2.0.2-beta.15] — 2026-10-12 — actor cards, no male actors

### Changed

- The scraper shows each actor as a card with **all her photos**. Click a photo
  to make it the one shown in the actor browser and movie details (green frame
  and check mark). An actor without a photo shows why: not found on the photo
  sites, photo search waiting, or no photo yet. (#1903)
- **Male actors are left out.** JAV-GURU, R18.dev, Warashi and JavLibrary list
  only actresses; MissAV and JavTrailers list the whole cast. When an
  actress-only site found the movie, names only MissAV/JavTrailers give are
  hidden and not saved. A small line under the actors lists them - click a name
  to keep it after all. (#1903)
- The same actor is now also saved only once, whatever the spelling (before,
  only the screen showed her once). (#1903)
- The Play button in the scraper is much smaller, so there is more room. (#1903)

## [2.0.2-beta.14] — 2026-10-12 — less drive work after starting

### Fixed

- Kuraya no longer walks through every folder on all your library drives a few
  minutes after every start. That check now runs at most once a day; in between,
  the list from the cache and the live folder watcher are used. (#1901)
- The inbox subtitle check after starting only opens inbox folders that changed
  since the last check, instead of all of them. Folders with a Japanese
  subtitle still waiting for translation are still checked every start. (#1901)
- The scraper no longer lists the same actress several times when sites spell
  her name differently ("Kitagawa Haruka", "Haruka Kitagawa", "Kitagawaharuka",
  "Anna KAMI"). The first spelling is kept, and her photo is found for every
  spelling. (#1902)

## [2.0.2-beta.13] — 2026-10-12 — actor photos while you scrape

### Added

- Scraping a movie now also fetches photos and bios for its actors in the
  background (Task Console: "Actor photos & bios (after scraping)"). No
  separate actor scraper run needed for new movies. It waits while you run the
  actor photo scraper yourself, and you can pause or stop it. (#1899)
- The scraper shows a small photo before each actor name. Click it to see all
  her photos and tick the main photo used by the actor browser and movie
  details. (#1900)

### Fixed

- A chosen main actor photo was forgotten after a restart. (#1900)

## [2.0.2-beta.12] — 2026-10-12 — every control has a tooltip, no dead buttons

### Fixed

- The last controls without a tooltip got one. Buttons that did nothing when
  clicked are gone: the previous/next arrows and the edit pencil in the movie
  details window, and the help icon in the duplicate window. (#1898)
- Genre review → the **"Add to..." list** next to an unknown genre now works: the
  genre is added to the category you pick and kept for sorting. Before, picking
  a category did nothing. (#1898)
- The "fill bios" switch in Media Tools explains in plain words what it does. (#1898)

## [2.0.2-beta.11] — 2026-10-12 — every button explains itself; nothing personal in the public edition

### Added

- **Every button, switch, tab, menu entry and dropdown now has a tooltip** that
  says in plain words what it does (and, for risky ones, what happens to your
  files). About 1,430 controls in total — each text was written from what that
  control really does, not guessed. (#1891)
- All tooltip texts are collected in one list, `docs/TOOLTIP_TEXTS.txt`, so a
  button can be found by screen, label or icon — the raw material for the user
  manual. It is rebuilt with `python tools/dev/Export_Tooltips.py`. (#1892)

### Fixed

- The subtitle watcher that starts with Kuraya now watches **your** library and
  inbox folders from Settings. Before, it looked at three fixed folders from the
  developer's PC and did nothing on yours. (#1897)
- The public download no longer contains the developer's own tools, folder names
  or notes: only the scripts Kuraya really starts are included, and every release
  is checked for personal data before it can be published. (#1897)
- Media Tools → Metadata: with all sections open the page showed a yellow
  "BOTTOM OVERFLOWED" stripe and hid the lower buttons. The controls area now
  scrolls. (#1893)
- Actor photo scraper: a run that started from an old, left-over resume point
  skipped every actor ("Actors remaining: 0", everything 0). The scraper now
  ignores a resume point that is not in the current list and starts from the
  beginning. (#1894)

### For developers

- The tooltip guard (`#1860`) now checks all of `lib/` (not just `lib/ui/`) and
  more control types (tabs, list tiles, dropdowns, dialog options). Baseline: 20
  controls left, all explained in `docs/TOOLTIP_TEXTS.txt`. (#1895)

## [2.0.2-beta.10] — 2026-10-12 — one editor, series names, JavGuru links, no extra windows

### Changed

- Right-click: **Edit Everything…** is the one editor (title, genres g1–g4,
  metadata and files on one page). The separate Edit Genres / Edit Metadata /
  Rename items are gone; the full file editor and the renamer are buttons in
  it, and it has a clear **Done — Close** button. (#1869, #1870, #1872)
- Changing genres or a series name for a movie in a series asks: only these
  movies, or the whole series? Renaming a series lists every movie in it. (#1868, #1877)
- The editor shows the current Series / Studio / Director, also when several
  movies are selected. (#1874, #1875)
- Series Browser: no more "choose a source" — all sites are merged; a renamed
  series is still found by its original name; outlet (5GVG-…) and FANZA (DK…)
  editions count as owned; new filter **Uncensored available**; counters follow
  the filters. (#1878, #1879, #1880, #1881, #1884)
- Scraper: the series name you pick or edit is the one saved; the movie's own
  series name comes first; starred R18.dev words are filled in. (#1887, #1888)
- Subtitles: a website's uniform tag alone no longer blocks subtitles (184
  movies freed). (#1889)
- Tray icon library updated (hot restart no longer leaves a ghost icon). (#1871)

### Fixed

- JavGuru download links work again (also the -MR uncensored posts), shown as
  UNC. (#1882, #1883)
- Clicking the taskbar icon opened a new Kuraya each time instead of showing the
  open one. (#1885)
- The window froze for seconds when you came back to it. (#1886)
- Recent searches: newest on top, no half-typed entries. (#1876)
- Actor photos: no more photos of a different actress with the same first name;
  imggle.net photos download again. (#1890)

## [2.0.2-beta.9] — 2026-10-11 — Edit Genres is back in the right-click menu

### Fixed

- Right-click → Edit ▸ → **Edit Genres g1–g4…** is back (it went missing when
  the menu was put into groups). For a movie in a series it asks whether the
  change is for this movie only or for the whole series. Works for one movie
  and for several selected movies. (#1867)

## [2.0.2-beta.8] — 2026-10-11 — picking a movie works the first time

### Fixed

- In the scraper, picking the right movie from "Multiple Movies Found" seemed
  to need two or three tries. The first pick did work, but loading that page
  can take up to 1½ minutes and the card kept saying "Select one" meanwhile.
  The card now says it is fetching, and clicking it again just tells you to
  wait instead of starting over. (#1866)

## [2.0.2-beta.7] — 2026-10-11 — transcribe really runs; clean installs

### Fixed

- Subtitles were "made" in a fraction of a second: the speech-to-text step
  could not start, but the app still called the movie transcribed, and the
  translate step then marked it as a movie without speech. Now a step that
  did not run is reported as an error with the reason, the movie is tried
  again later, and it is never marked "no speech". The 9 movies wrongly
  marked today were un-marked. (#1864)
- The app now finds its own scripts next to Kuraya.exe as well, not only in
  the folder it was started from. (#1864)

### Changed

- Installing a new version first removes the old program files, so nothing
  from an older version is left behind. Your settings, logs and cache are
  kept. (#1865)

## [2.0.2-beta.6] — 2026-10-11 — clickable while the Task Console runs on Auto

### Fixed

- With the Task Console on Auto, the app could hang for up to 13 seconds at a
  time. The subtitle job re-read every subtitle file of all your favourite
  movies over and over, although they all have English subtitles already. It
  now uses the list the app already keeps in memory and only reads the drive
  for favourites that still need a subtitle. (#1863)

## [2.0.2-beta.5] — 2026-10-11 — calmer start-up

### Fixed

- After a restart the drives worked hard for several minutes and the app felt
  frozen. Two start-up jobs read every movie folder on all drives at the same
  time, and one of them made the window wait for each read. The picture
  look-up now reads the drives in the background without blocking the window,
  and the full folder check waits 5 minutes so it does not compete with it.
  (#1862)

## [2.0.2-beta.4] — 2026-10-10 — tooltips in the right-click menu

### Changed

- Every entry in the right-click menu, including the group names, now shows
  a short explanation when you rest the mouse on it for half a second. (#1859)

## [2.0.2-beta.3] — 2026-10-10 — tidy right-click menu

### Changed

- The right-click menu on a movie is now grouped: Play, Open Folder, Movie
  Details and Quick Edit at the top, then **Edit ▸ Scrape ▸ Subtitles ▸ Mark ▸
  Organize ▸** (and Find ▸ / Tools ▸ in the full version), and Delete last in
  red. Picking a group opens it in the same place; **‹ Back** goes up again.
  Several selected movies get the same groups. (#1858)
- "Flag for Review" is now called **Mismatch**, the same word as on the movie
  card and in the remote, so it is easy to find and remove. (#1858)
- Removed from the menu: Edit Genres (Quick Edit does it), and items that did
  nothing yet (Hide from Library, Check Scrapers for several movies) or belong
  to the old subtitle pipeline (Whisper queue, Boost audio). (#1858)

## [2.0.2-beta.2] — 2026-10-10 — the remote finds the PC by itself

### New

- The Android remote no longer needs the PC's IP address typed in. When it
  starts and can't reach the PC, it looks for Kuraya on your Wi-Fi and
  connects by itself. In the remote's Settings there is also a
  **Find my PC automatically** button. Needs remote 2.0.1 or newer. (#1855)

## [2.0.2-beta.1] — 2026-10-10 — duplicates show with the Fanart flag

New version line 2.0.2 (2026-10-10).

### Fixed

- The Duplicates folder movies were added without their fanart/poster
  information, so with **Flags: Fanart** (the normal setting) they were still
  hidden. They are now read like every other movie in the library. (#1853)

## [2.0.1-beta.35] — 2026-10-10 — Duplicates source shows the duplicates

### Fixed

- Choosing **Duplicates** as source showed nothing. The Duplicates folder is
  now sorted in sub-folders (maker, genres …), but the app only looked at its
  top level, so it never found the movie folders inside. It now looks through
  all sub-folders every time. (#1852)

## [2.0.1-beta.34] — 2026-10-10 — faster keyword search

### Fixed

- A keyword search could take almost 3 minutes: MissAV, JavTrailers and
  JavLibrary each waited 75 seconds for an Edge tab stuck on a Cloudflare
  check before trying another way. After one such wait, the app now skips the
  Edge tab for that site for 5 minutes and uses FlareSolverr straight away
  (about 15 seconds). (#1851)

## [2.0.1-beta.33] — 2026-10-08 — real uncensored badge in search

### Fixed

- Movies whose code contains "UC" (JUC-, RBUC- …) were shown as an
  uncensored upgrade ("UC · HAVE CENSORED") in search results, and the links
  found were the normal censored version. The uncensored check now looks for a
  separate "uc" tag, never letters inside the movie code. (#1850)

## [2.0.1-beta.32] — 2026-10-08 — no 2-minute freeze after the subtitle scan

### Fixed

- After the subtitle job finished scanning, the app froze for minutes while it
  sorted the list, because it read every folder's date from disk again and
  again. Each date is now read once, without blocking the app. (#1831)

## [2.0.1-beta.31] — 2026-10-07 — no freeze while the subtitle job scans

### Fixed

- The app no longer freezes while the Task Console shows "Scanning..." for
  Transcribe + Translate. The job used to walk every folder on all library
  drives and open every subtitle file; it now asks Kuraya's own movie list
  which movies have no English subtitle and only checks those. (#1830)

## [2.0.1-beta.30] — 2026-10-07 — catch short freezes

### Changed

- The freeze watchdog now records every hang of 3 seconds or more (was 8), so
  short freezes show up in the log with what the app was doing. (#1829)

## [2.0.1-beta.29] — 2026-10-07 — choose your Subtitle Edit

### Changed

- New setting "Subtitle Edit program" (Settings > Paths > Tools): the
  Subtitle Edit that right-click > Open in Subtitle Edit starts. Point it at
  Subtitle Edit 5 to use that one. Before, the path was fixed to
  C:\Program Files\Subtitle Edit. (#1828)

## [2.0.1-beta.28] — 2026-10-07 — no freeze when the remote refreshes

### Fixed

- The PC no longer freezes when the Android remote loads or refreshes its
  movie list. The PC used to scan the whole Duplicates folder from disk (with
  an ffmpeg check per movie) every time; it now uses the list it already has
  in memory. (#1826)

## [2.0.1-beta.27] — 2026-10-07 — icon 20 % bigger

### Changed

- The Kuraya icon is zoomed in another 20 %. (#1825)

## [2.0.1-beta.26] — 2026-10-07 — icon without the square

### Changed

- The Kuraya icon is now just the sun and the dancer, without the dark square,
  so it fills the whole icon and looks as big as the other apps on a dark
  taskbar. (#1824)

## [2.0.1-beta.25] — 2026-10-07 — bigger icon

### Changed

- The Kuraya icon is zoomed in 25 % on the logo, so it looks bigger on the
  taskbar and the desktop. (#1822)
- Kuraya now gives Windows its icon in the exact size your screen needs, big
  and small, instead of one size Windows had to scale. (#1823)
- The Android remote has the Kuraya logo as its app icon, and a dark Kuraya
  start-up screen with a big logo. (#1821, #1822)
- The public remote hides New Releases (it is all about download links), and
  Tube search on the remote works in the public build too. (#1820)

## [2.0.1-beta.24] — 2026-10-07 — settings safety copy

### Fixed

- Kuraya now keeps a second copy of your settings in `%APPDATA%\Kuraya`.
  If the settings file in the Kuraya folder is ever missing, Kuraya restores
  from that copy instead of starting empty (no libraries, an empty cache).
  (#1819)

## [2.0.1-beta.23] — 2026-10-07 — easier setup

### Changed

- Setup -> browser extension: one button per browser you have ("Add to Edge",
  "Add to Chrome"). It opens the browser's extensions page and copies the
  extension folder for you, so you only switch on Developer mode, click
  "Load unpacked" and paste. (Browsers only let you add an extension yourself.)
  (#1817)
- Setup -> JDownloader 2: "I have it - browse" to point at JDownloader2.exe
  yourself, and "Choose watch folder" with a folder picker. (#1817)
- The welcome guide on an empty library has a close button. "Show the welcome
  guide" brings it back. (#1818)

## [2.0.1-beta.22] — 2026-10-06 — subtitles after scraping

### Fixed

- Movies that come from the Pre-Inbox now get their English subtitle in the
  Inbox after scraping. Before, the subtitle job looked for them in the old
  Pre-Inbox folder, did not find them, and showed "done" in the Task Console
  without making a subtitle. (#1815)
- The app no longer freezes for about half a minute when many Pre-Inbox movies
  move to the Inbox at once. Each new folder used to reload the whole library
  to look itself up. (#1816)
- Pre-Inbox no longer seems to run twice: "Item n of N" now counts only the
  movies that still need work. (#1814)

## [2.0.1-beta.21] — 2026-10-06 — covers in Compare & decide

### Fixed
- Pre-Inbox → **Compare & decide** shows the covers (fanart + poster) of both copies again instead of "No images available" (#1813)

---

## [2.0.1-beta.20] — 2026-10-06 — browser extension explained

### Changed
- **Setup → Tools** explains the optional **browser extension for Edge/Chrome** (faster scraping of Cloudflare-protected sites) with step-by-step install and a button that opens its folder. Also on the website and the project page (#1812)
- Browser extension 1.7.15 — talks to Kuraya on this PC only (#1811)

---

## [2.0.1-beta.19] — 2026-10-06 — copy text again

### Fixed
- You can select and copy text again — actress names, DVD-IDs, titles — in **Movie Details**, the **Scraper** and the **Pre-Inbox** comparison (#1810)

---

## [2.0.1-beta.18] — 2026-10-06 — bigger icon

### Changed
- The Kuraya icon fills its whole space, so the sun and the dancer look about a third bigger on the taskbar and in the Start menu (#1809)

---

## [2.0.1-beta.17] — 2026-10-06 — no more freeze at start

### Fixed
- **Kuraya froze for up to two minutes after starting** with a big library. A cover-image warm-up that was meant to run in the background read every movie folder before the first screen. It now really runs in the background and the window responds straight away (#1807)

---

## [2.0.1-beta.16] — 2026-10-06 — updates built in

### New
- **Automatic updates:** Kuraya tells you when a new version is out and installs it with one click (Install now / Later / Skip this version). Also under **Help → Check for updates**. Your settings, folders and library are kept (#1805)
- **Only one Kuraya at a time** on the same library cache — starting it again brings the open window to the front instead of risking damage to the database (#1804)

### Changed
- 21 software libraries updated to their latest safe versions, including two that their makers had withdrawn (#1803)

---

## [2.0.1-beta.15] — 2026-10-06 — measuring the startup freeze

### Changed
- Kuraya measures how long the first sort/filter of a big library takes and records it in the log, to find the cause of a freeze some users see right after starting (#1802)

---

## [2.0.1-beta.14] — 2026-10-06 — Duplicates folder, correct explanation

### Changed
- The **Duplicates folder** is for DVD-IDs that clash: two *different* movies with the same DVD-ID. "Keep both" moves both there so neither overwrites the other — now explained in Settings → Folders, on the website and on GitHub (#1796b)

### Fixed
- The welcome screen no longer flashes at every start while your library is still loading — you see "Loading your library…" instead (#1801)

---

## [2.0.1-beta.13] — 2026-10-06 — subtitles must fit

### Changed
- When a new copy replaces a movie you own, its old subtitle is only kept if it **fits**: same length = kept; only a different intro = every line is moved to match the new audio (lip-sync); anything else = the old one is switched off (.old) and a new subtitle is made from the new copy's own audio (#1799)
- Pre-Inbox: a movie you already own now says **"WAITING FOR YOU"** with its own **Compare & decide** button, instead of an hourglass that looked frozen (#1800)

### Fixed
- Pre-Inbox: after deciding, the movie's card disappears instead of staying as "waiting" (#1800)

---

## [2.0.1-beta.12] — 2026-10-06 — subtitles: only what is missing

### Changed
- Automatic transcription + translation works through **Favourites → Inbox → Library** and only takes movies **without** an English subtitle. An existing subtitle is never redone automatically (right-click still can). When nothing is missing, the graphics card is free for the other jobs (#1798)

---

## [2.0.1-beta.11] — 2026-10-06 — Duplicates folder explained

### Changed
- Website explains what the **Duplicates folder** is for (#1796)

---

## [2.0.1-beta.10] — 2026-10-06 — cleaner toolbar

### Changed
- Toolbar: every button is a dark chip with a white icon, in every dark theme (#1795)
- Toolbar: the left and right sides are balanced, so the search box is never cut off (#1795)

### Fixed
- Setup always shows the folder page with **Browse**, also when you update — it used to skip it and install over the last folder (#1794)

---

## [2.0.1-beta.9] — 2026-10-06 — Help and problem reports

### New
- **Help** button (blue ?, top right): *What every button does*, *Troubleshooting* and **Report a problem** — Kuraya saves a log report on your Desktop and opens the problem page; just drag the file in. The report never contains passwords, API keys or settings (#1793)
- **Troubleshooting** page with quick fixes for the most common problems: fetterbr61.github.io/Kuraya/troubleshooting.html (#1793)

### Fixed
- Actor Photos said "With photo 0" although photos were there (#1792)
- A "?" placeholder picture was saved as an actress photo (#1792)

---

## [2.0.1-beta.8] — 2026-10-06 — actor photo sources shown

### Changed
- The actor photo scraper shows which sources answered for each actress (Warashi, JavDatabase, DMM, SexTB) and counts all four at the end — before, only Warashi was listed although all four were used (#1791)

---

## [2.0.1-beta.7] — 2026-10-06 — Actor Photos fix

### Fixed
- Media Tools → **Actor Photos** showed a grey screen on a new install (no actor photos yet) (#1789)

---

## [2.0.1-beta.6] — 2026-10-06 — move folder content

### New
- Changing a folder in Settings asks whether its **content should move along**. Same drive = instant; another drive = copy first, then Kuraya asks before removing the old copies. Nothing is ever overwritten, and you can stop it in the Task Console (#1788)

---

## [2.0.1-beta.5] — 2026-10-06 — work folders ready

### Changed
- The Subtitle queue, Hardsub extraction and Duplicates folders are created inside the Kuraya folder automatically when they are not set yet. Folders you chose yourself are never changed (#1787)

---

## [2.0.1-beta.4] — 2026-10-06 — installer folder fix

### Fixed
- Setup no longer puts Kuraya in a doubled `...\Kuraya\Kuraya` folder left over from an old version — it suggests the right folder and brings your settings along (#1786)
- Choosing your own library folder in Setup replaces Kuraya's empty starter folder, so you don't end up with two libraries (#1785)

---

## [2.0.1-beta.3] — 2026-10-06 — version in the title

### Changed
- The window title shows the version right after the name, e.g. "Kuraya 2.0.1 Beta 3" (#1784)
- New help page on the website: **what every button does** — fetterbr61.github.io/Kuraya/buttons.html (#1783)

---

## [2.0.1-beta.2] — 2026-10-06 — public version tidy-up

### Changed
- Scat Japan, JAV Porn Club, Pornolab, Rinryu and Body Fluids are gone from the public version everywhere: scraping, **Scraper Calibration** and **Settings** (#1778, #1782)
- **Local & LAN browser** works like the Android remote: only movies are shown (no torrents, subtitles or installers), plus Home, **All movies** (every movie in all subfolders) and **Not in app** (hide movies already in your library) (#1781)

---

## [2.0.1-beta.1] — 2026-10-06 — Kuraya 2.0.1 Beta

Kuraya moves to version **2.0.1 Beta** (the 0.9 betas above were the first test rounds).

### Changed
- **Tube browser** is back in every version — browse, play and keep favourites; downloading stays switched off in the public version (#1776)

---

## [0.9.0-beta.15] — 2026-10-06 — new logo position

### Changed
- The Kuraya logo: the dancer now sits lower in front of the sun (program, Setup and tray icon) (#1775)
- The logo is shown as a faint background behind the library (#1775)

---

## [0.9.0-beta.14] — 2026-10-06 — Kuraya's own player everywhere

### Fixed
- **Play** in Movie Details, the duplicate compare and the multi-file window opened Windows' default player (VLC). They now use Kuraya's own player (#1772)
- Series Browser showed a blank card for an owned movie whose cover was only on disk (#1774)

### Changed
- The "AI SUB" / "ENG SUB" badges are gone from the movie card — the T / E / D letters at the bottom already show it (#1773)

---

## [0.9.0-beta.13] — 2026-10-06 — New Releases button

### Changed
- **New Releases** has its own big button in the top toolbar (it was hidden in the View list). Press it again to go back to your library (#1769)
- The big toolbar buttons are always **centred** in the window, whatever is on the left or right (#1770)
- **Tidier filter and sort lists** (#1771):
  - **Sort** keeps only real sort orders (12 instead of 18)
  - **Content** drops options that repeat the badge letters, and gains the two "Censored: checked for uncensored?" lists (moved from Sort)
  - **Badge letters** now match the movie card: subtitles are filtered by **T** (transcript), **E** (English made by Kuraya) and **D** (downloaded English)
  - **Flags** drops a duplicate of "Minor-flagged"

### Fixed
- "Soft Eng Subs" actually listed movies with **burned-in** subtitles — the wrong-named option is gone (#1771)

---

## [0.9.0-beta.12] — 2026-10-06 — English subtitles without a key

### New
- **Free English subtitles.** Without a DeepSeek key, Kuraya now makes English straight from the movie audio with Whisper (the same as Subtitle Edit's "Translate to English"). Free and on your own PC; the English is rougher (#1767)
- **DeepSeek key box** in Setup → Tools, plus a one-time popup explaining what the key is, what it costs (about 3 US cents per movie) and how to get one. Add a key and Kuraya makes better English and upgrades the free subtitles automatically (#1766, #1767)

- **Beta testers wanted** section on the project page and in the release notes (#1768)

### Fixed
- A translation that failed no longer shows as "finished — sub ready" (#1767)

---

## [0.9.0-beta.11] — 2026-10-06 — clearer welcome screen

### Fixed
- The welcome screen now says when your folders are set but the library is still empty, and shows how many movies are **waiting in your Inbox** with a **Process Inbox** button right there (#1765)
- Step 2 (helper tools) gets its green tick once FFmpeg is installed (#1765)

---

## [0.9.0-beta.10] — 2026-10-06 — the Kuraya logo

### Changed
- The **Kuraya logo** (dancer in front of the rising sun) is now the program icon — Kuraya.exe, the installer, the taskbar, the Start menu and the system tray (#1763)

### Fixed
- Setup: choosing a folder with **Browse** installs into exactly that folder — no extra `Kuraya` subfolder added (#1764)

---

## [0.9.0-beta.9] — 2026-10-06 — a real Windows installer

### New
- **Kuraya-Setup.exe** — a normal Windows installer: Start-menu entry, optional desktop shortcut, uninstall from Windows Settings > Apps. No administrator rights needed (#1761)
- **Updating = run the newer Setup**: it finds your installation and replaces only the program files — settings, folders, cache and tools stay (#1761)
- The zip stays available as a portable alternative (#1761)

---

## [0.9.0-beta.8] — 2026-10-06 — updates keep your settings

### Changed
- The download now always unpacks into **one folder called `Kuraya`** — unzip a new version to the same place, answer **Replace**, and your settings, folders, cache and tools stay (#1760)
- If a new version is unzipped somewhere else, it **takes over the previous install's settings** on its first start — no Setup, nothing to set again (#1760)

---

## [0.9.0-beta.7] — 2026-10-06 — cleaner transcribe progress

### Fixed
- The Transcribe card in the Task Console no longer fills up with technical library warnings — it shows only the movie and its progress (#1759)

---

## [0.9.0-beta.6] — 2026-10-06 — quieter start, simpler toolbar

### Changed
- A new install starts with background tasks **Auto OFF** — nothing runs on its own until you switch Auto on in the Task Console (#1758)
- Developer tools removed from the public toolbar: Ollama vs DeepSeek comparison, Subtitle Coverage matrix, NMP standard clean-up, Genre/Tag web search (#1758)

---

## [0.9.0-beta.5] — 2026-10-06 — cleaner cards and sort panel

### Changed
- **One status row on the movie card**: `V F P N │ B T E D` at the bottom — Video, Fanart, Poster, NMP │ Burned-in, Transcript, English made by Kuraya, Downloaded English. The separate S/E/D boxes at the top are gone; hover a letter to see the files behind it (#1756)
- **Sort panel in the scraping window tidied**: "type path" and "re-read" are small icons with tooltips, "confirm" (apply to the whole series) only shows when the movie has a series, and the four 🔗 g1–g4 chips are one compact chip (#1757)
- The **auto-sort** switch moved from the scraping window to **Settings > Scraping** — it was a global setting, not about the movie on screen (#1757)

---

## [0.9.0-beta.4] — 2026-10-06 — loading screen, Setup and a welcome guide

### Fixed
- The **Setup window now opens by itself** on a new install — it never did, because it was only triggered when movies were already in the database (#1750)
- No more PowerShell / console windows popping up — Kuraya now has one hidden console that all its helper programs share (#1752)
- The close dialog was in Danish — now English ("Quit? Do you want to close Kuraya?") (#1751)
- The Task Console no longer pops up on its own when Auto is switched OFF — open it from the toolbar when you want it (#1750)
- The window no longer stays white while Kuraya starts: a loading screen with a spinner shows what is happening (#1749)
- The first start of a new install is much faster — the scraper health check (which test-scrapes several sites, about a minute) now runs in the background (#1749)

### New
- A new install **creates its own Library, Inbox and Pre-Inbox folders** inside the Kuraya folder, so it works at once; Setup explains you can change them any time in Settings > Paths (#1754)
- The **CF Cookie Bridge** browser extension (Edge/Chrome) is now in the download, in the `Browser extension` folder — it makes scraping Cloudflare-protected sites fast (#1753)
- **Welcome guide** on an empty library: the four steps to your first movies, with Open Setup and Scan library buttons (#1750)

---

## [0.9.0-beta.3] — 2026-10-06 — no more fixed drive folders

### Fixed
- Removed every remaining folder fixed to the developer's drives: sorting fallback (one fixed drive → the movie's own drive), genre-sort base folders (→ your library folders), converter order, series-browser download folder (→ your Downloads, setting `downloadFolder`), folder-browser thumbnails (`C:\Temp` → `Cashe\video_thumbs`), ImageMagick (`H:\` → setting `imageMagickPath` or PATH), Desktop paths (→ your own home folder) (#1747)
- A new test fails the build if a fixed drive folder ever returns to the code (#1747)

### Changed
- Setup's tool list (full version only) also lists JDownloader 2 and uTorrent (#1747)

---

## [0.9.0-beta.2] — 2026-10-06 — fixes from the first test install

### Fixed
- A new install pointed its Pre-Inbox (and hardsub folder) at the developer's own `K:\` drive — a new install now starts with **no** folders set; they are chosen in Setup (#1746)
- Default tool and folder paths lost their backslashes (`…DesktopTools`), so tools in `Desktop\Tools` were never found and the anime-whisper check looked in the wrong place — now tested with real values (#1746)
- A new install spread its cache files (`objectbox`, `series_cache`, …) over the program folder instead of `Cashe\` (#1746)
- The program is shipped as **Kuraya.exe** (was `new_media_player.exe`) (#1745)
- Project file guard can no longer move `settings.json` or other files the app reads (#1745)
- User guide: how to update and remove (there is no uninstaller — it is portable) (#1746)

### Changed
- GitHub repository tidied (root 179 → 25 files; no library lists) and a PayPal donate button added (#1745)
- The source on GitHub now includes the build files (`CMakeLists.txt`) and app icons that the first upload missed (#1746)

---

## [0.9.0-beta.1] — 2026-10-06 — first numbered version (TEST version)

Everything built before this date (#1–#1723) is the base of this version; the
full history is in FEATURE_REGISTRY.md. Highlights of the last stretch:

### New
- **Kuraya name, slogan and branding** — "Where Your Japanese Adult Movies Lives." (#1727, #1730, #1733, #1736)
- **Public build** — download / torrent / link features hidden behind the public-build switch, with a preview button (#1726, #1728)
- **Movie Details page** (#1724)
- **R18.dev** as a metadata source and as a series source (#1725, #1731, #1734)
- **First-start Setup** — choose folders, see which helper tools are missing, download portable tools into `Kuraya\Tools`; a feature that needs a missing tool now says so (#1741)
- **Version number + changelog** (#1742)
- **User guide** — HOW_KURAYA_WORKS.txt in the download and docs/how-kuraya-works.md (#1743)

### Fixed
- g1 genre no longer takes the "receiver" word (Submissive-Woman, Amateur-Girls) as the one in control (#1738)
- JavLibrary link lookups run one at a time, 4 s apart — a burst had triggered a Cloudflare ban (#1739)
- No user-specific `C:\Users\...` paths left in the app or the scripts it runs (#1740, #1740b)
- Video Repair failed every swap with "file in use" (#1735)
- Task Console overflowed at the bottom (#1737)
- Hardsub-OCR banner showed program code (#1729)
