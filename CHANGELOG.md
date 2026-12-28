# Kuraya — Changelog

The public versions of Kuraya, newest first. Each version lists what changed since the public version before it.

---

## 2.0.10-beta.1 — 2026-12-28
- The licence now says that Kuraya is free for personal use only. Commercial use is not allowed without written permission.
- The licence now says that you alone are responsible for how you use Kuraya and for what you open, get or keep with it. Kuraya is not responsible for it.
- Kuraya and Kuraya Remote: the About window, and the first-start setup of Kuraya, show the same two points: free for personal use, and you are responsible for your own use.

## 2.0.9-beta.1 — 2026-12-26
- Search: a choice Internet / My library / Both sits above every search tab of New Releases. "My library" searches your own movies only; "Both" shows the movies you have first, with a green HAVE mark. A search word also finds its related words.
- Search: AI Scene, Similar and Refine use only the local AI model on your PC. A search that asks the local AI has a Stop button, and it waits by itself while another program does heavy work.
- Search: keyword and actress searches find movies on MissAV again.
- Subtitles: lines that the speech model invents over moaning ("please take a break") are heard again by a second speech model before translation. Whispering is caught better, and the translator's own notes no longer show in the subtitle.
- Subtitles in the background are faster: movies run in blocks of 10, the sound is prepared ahead, and no movie is translated twice. The cards show how far a job is and why a job waits.
- Compressing a movie and making a subtitle never run at the same time. The job that comes last waits and starts by itself.
- Tube: a film you already have can play from your own archive or from a site. The related films of a film with a DVD-ID are films with a DVD-ID, and the big picture is sharper. In Kuraya and in Kuraya Remote.
- Kuraya Remote tells you when a newer Remote is out, and it has an About window. The Remote download for everyone is the public edition.
- FlareSolverr can run without Docker: give Kuraya the path to flaresolverr.exe, and Kuraya starts the program itself.
- The licence now also says that nobody may ask another person, a tool or a program to read, copy or change the code of Kuraya for them.
- New licence: from version 2.0.9, Kuraya is no longer under the MIT licence. It is still free to use. It may not be copied, changed or passed on. The names inside the compiled app are hidden in release builds.
- When a page needs the browser add-on and Edge is not open, Kuraya opens Edge by itself (by its full path, never the default browser). Before, this step ran only for a list of sites that was empty, so with Edge closed the page was not fetched.
- Browser add-on 1.7.27: a site tab that gives no answer no longer stops every later page of that site. Each call into a tab has a time limit, a tab that does not answer is replaced by a new one, and one job ends after 70 seconds at most. Reload the add-on in Edge to get it.
- Cloudflare: when FlareSolverr cannot solve the check of a site, it is not asked about that site again for 30 minutes. Before, each film waited 60 seconds for the same answer. The browser add-on is still tried.
- Kuraya Remote pairing: right after Kuraya starts on the PC, a paired phone or tablet could be told "not paired" once, and the PC showed the "pair a device" bar for it. A device paired in that same moment could also remove the earlier devices from the list. Now every call waits until the device list is read.
- A message with a button (Undo, Open, Copy path, Pair a device, Rescue) goes away by itself again after a few seconds, on the PC and in Kuraya Remote. It stayed on the screen until you pressed its button.
- Subtitles: the English translation shows one wording for each line. Two choices with a slash ("strange/weird") and extra words in brackets no longer show.
- Subtitles: the text Kuraya gives the local translation model no longer shows two words with a slash between them, and two entries in the word list give one English wording.
- Subtitles: the cleaner that takes the translator's notes out of a line changes only a line that holds a note. Before, it also took the space before a question mark out of normal lines, and the last star of a sound written in stars.
- Subtitles: a spoken line that starts like a note of the translator is kept. Before, a line such as "*kiss* Wait, not yet" was cut at "Wait", and a line with "Correction:" or "the prompt" could be dropped.
- Subtitles: when the local translation model writes a line with two choices, with words in brackets or with a note, Kuraya gives the line back to the model one time to write it as one clean sentence. The new line is used only when it is clean and adds nothing new. Before, such a line was only cut down by the cleaner.

## 2.0.8-beta.45 — 2026-12-19
- Subtitles: the local model on your own PC (Gemma) now translates subtitles by default, free and private. DeepSeek is used only when you pick it yourself as Subtitle translator; a saved key alone sends nothing.
- Subtitles: local translation is faster and more reliable. A looping answer is stopped after seconds, no line is dropped because of how the model numbers its answers, and a subtitle with empty or untranslated lines is refused instead of saved.
- Subtitles for films that are not spoken in Japanese: right-click > "Transcribe + Translate — other language…" and Media Tools > Transcribe Folder ask which language is spoken. Chinese and Korean speech is written down in its own language first and then translated to English.
- Subtitles: filter the library by who made the English subtitle (local Gemma or DeepSeek). A film that gets a new subtitle moves to the top of "Recently Added".
- Kuraya Remote: a paired phone or tablet can again browse every drive and pick any folder (Kuraya's own folders and Windows stay closed), and notes from the Remote's "My notes" page are also saved on the PC.
- A click outside a small window or menu closes it again, with the left or the right mouse button.
- The guides and the website now say it right: the local model on your PC translates subtitles by default, and DeepSeek is used only when you pick it yourself.

## 2.0.8-beta.9 — 2026-12-14
- Kuraya, the Setup and Kuraya Remote for Windows now start on a Windows PC that has never had the Microsoft Visual C++ runtime. Before, a clean Windows 11 stopped with "MSVCP140.dll was not found". The three runtime files now ship next to the program.
- Kuraya Remote for Windows no longer crashes when a video starts on some Intel graphics laptops. If a video ever brings the Remote down, the next video plays in safe mode (no graphics-card decoding), so it cannot happen again.
- Kuraya Remote for Windows: playback is smooth. It no longer stutters every 10 seconds (the Remote kept an unused copy of the whole film list in its settings and rewrote it with every position save), it loads up to 2 GB of the film ahead, and the version number changes with every build. (#2298-#2300, #2297)
- Every search box: put words in quotes for an exact phrase - "school girl" finds those two words in that order. Without quotes the words may be in any order, as before.

## 2.0.8-beta.7 — 2026-12-12
- Updated helper packages to newer versions with bug fixes: web requests (http 1.7.0), file picker (13.6.1), cover image cache, tray menu, HTML/XML reading and logging. No change to how Kuraya works.
- Kuraya is now built with Flutter 3.50.2 (it was 3.50.1), a bug-fix update of the framework Kuraya runs on.
- Packages updated: `cached_network_image` 4.0.7 → 4.1.1, `file_picker` 13.4.1 → 13.6.1, `html` 0.15.7 → 0.15.8, `http` 1.6.0 → 1.7.0, `talker` 5.2.0 → 5.3.0, `talker_flutter` 5.2.0 → 5.3.0, `tray_manager` 0.9.1 → 0.9.2, `xml` 7.1.0 → 7.2.0.

## 2.0.8-beta.5 — 2026-12-05 — FlareSolverr only on this PC, and less disk writing
- FlareSolverr set up by Kuraya now listens on this PC only (it was open to the whole network, without a login).
- FlareSolverr no longer writes to the disk all the time, and its browser sessions are closed when they are not used and when Kuraya quits.
- When Kuraya had to rebuild FlareSolverr it also removed every other stopped Docker container on the PC. It now touches only its own.
- The website and the project page now say what Kuraya is in the words people search for: a free JAV movie manager, organizer and scraper for Windows. The site map has every page with today's date.

## 2.0.8-beta.1 — 2026-11-29 — Movies imported by title keep their names, a licence, and clearer guides
- Saving a movie that was imported by its title (Edit details > Save) emptied its title, marked it as a DVD-ID movie and renamed its folder and video to 'Title Unknown - Rescrape'. Now it keeps its title, its names and its 'imported by title' mark, so it is never searched on the movie sites. Added genres are saved.
- Saving in Edit details no longer changes the date a movie was added to today.
- Kuraya now has a licence: MIT. Kuraya is provided as is, without any warranty. The video player inside Kuraya (libmpv) keeps its own licence (LGPL version 3); its notice and licence texts now come with Kuraya.
- The README, the guide, the release notes, the About box and the first Setup page now say clearly: Kuraya hosts no video and provides no video content, links come from public websites, and you are responsible for your own files.
- The guides said that every movie needs its DVD-ID in the file name. That was wrong: a movie without one can be imported by its title (Media Tools > Import folder (no DVD-ID)). The README, both guides, the website and the browser helper's guide now say that a DVD-ID is best, explain the title import and its Japan Femdom title search, and say that with a DeepSeek key the subtitle text is sent to DeepSeek. Buttons that open a web page now say they open it in Edge.
- Before each release the guides and the texts in the app are checked against the newest changes. A release stops until that is done.

## 2.0.7-beta.1 — 2026-11-29
- Warashi has been down for weeks. Kuraya now checks it once a day (every 6 hours while it is down) and skips it everywhere while it does not answer, instead of trying it for every actress and movie. It is used again by itself as soon as it answers.
- Japan Femdom now finds movies whose page address does not hold the movie code, by the file name written on the page (for example JGW-4873 and JP_old8). A code with a hyphen is searched with a space, because the site's search read the hyphen as 'not'. A code that only says 'volume 46' is never matched to another series' volume 46.
- Everything Kuraya opens on the web now goes to Edge, where its browser helper lives: help pages, movie pages, search pages and the helper itself. Your default browser is left for your own browsing. Folders, video files and magnet links open as before.
- A movie named by its title (for example Asian_femdom_Queens_Real_Live_2) was not found on Japan Femdom, although the site has it as 'vol. 2'. The scraper now compares only letters and numbers and ignores 'vol'.
- The scraper no longer says a movie is 'available on JavHard.net' when that site only repeated the search words.
- A page you opened yourself could land in the window the browser helper uses for websites, and the helper closed it within a minute. It now only closes pages it opened itself. Reload the helper in the browser's extension page to get the fix.
- The Android build files are updated to what the current Flutter needs (Gradle 9.5.0, Android Gradle Plugin 9.3.1, built-in Kotlin). Nothing changes for the Windows app.
- Two files like pg21a and pg21b are now seen as the two parts of one movie, also without a hyphen in the name. The automatic Pre-Inbox run keeps such parts in the Pre-Inbox, so you get the merge offer when you open it. Before, they went to the Inbox as two separate movies.
- Pre-Inbox and scraping always go before background subtitles. Two holes let a background transcription start just after Pre-Inbox began, and Pre-Inbox then waited minutes for it. Background subtitle work now waits before every graphics-card job, and Pre-Inbox never waits for a background picture check.
- MissAV moved its pictures to a new server, so series cards, tag and genre searches, New Releases and covers from MissAV were empty. They find the pictures on the new server again.
- On the series cards in the scraper, a movie you already own now shows the fanart from its own folder. Before, it waited for a picture from the website and stayed empty when the site gave none.
- JavGuru gave every movie an empty cover: the site moved its images to a new server. The scraper, the cover pictures, New Releases and the remote now find covers on the new server again. Title, genres and actors were not affected.
- Kuraya is now built with Flutter 3.50.1. The tray icon package and its native helper are updated to the versions that work with it. Nothing should change in how it looks or works.
- New movies that Pre-Inbox moves to the Inbox are put on the Inbox scrape list at once. Before, they could wait up to 5 minutes while a helper program ran, and the log said a scrape was starting when none started. Nothing starts a scrape by itself; you still press Scrape.
- Small updates of packages Kuraya is built with. Nothing changes in how it looks or works.
- The file and folder picker package is updated (file_picker 13.4.1). Nothing changes in how it looks or works.
- When the graphics card can not read a video (some 10-bit, 4:2:2 or MJPEG files), the converter tries it once more with the processor reading it, and the log says why. Before, the file failed.
- When Kuraya was closed in an unusual way (its window killed, a crash, the power went off), the next start writes that in the log.
- Packages updated: `cnativeapi` 0.5.10 → 0.6.2, `nativeapi` 0.5.10 → 0.6.2, `nativeapi_flutter` 0.5.10 → 0.6.2, `tray_manager` 0.8.3 → 0.9.1.
- Packages updated: `dbus` 0.8.0 → 0.8.1.
- Packages updated: `file_picker` 13.3.3 → 13.4.1.

## 2.0.6-beta.1 — 2026-11-21 — Security update for the Remote, and better subtitles
- When a phone, tablet or PC that is not paired tries to connect, Kuraya on the PC says so in a bar, with a button to pair it.
- The Remote app says "Not paired with Kuraya yet" with the steps and a Pair button, instead of a technical error.
- Please update Kuraya AND the Kuraya Remote app (phone, tablet, Windows). This version closes two security holes in the Remote server: a device on your network could read or remove files on the PC. The Remote must now be paired once with a code: in Kuraya open Settings > Network > Pair a device.
- When a PC guard for the graphics card is installed, Kuraya asks it before it uses the card. If another program has the card, the job waits and the Task Console shows why, with a Start anyway button. Without the guard nothing changes.
- A paired Remote showed "Refresh failed" when the old HTTP login was switched on. Fixed.
- Pairing the Remote failed with "expired code" when the old HTTP login was switched on. The old login now applies only when pairing is switched off.
- The Kuraya Remote must now be paired once. In Kuraya open Settings > Network and click Pair a device; type the 6-digit code in the Remote app. Devices that are not paired can no longer use Kuraya. Update the Remote app too: an older Remote can not pair.
- The Remote can now only open, play and move to the trash files inside your movie folders: the library folders, the inbox, the pre-inbox and the duplicates folder. Before, a device on the same network could read or remove any file on the PC while Kuraya ran. To browse another folder from the phone (for example a download folder), add it in Settings > Network > Remote folders.
- Help has a new entry, Give feedback. It opens a short form in your browser: what works, what broke, what is missing. It takes two minutes.
- The Kuraya page on GitHub now has a short feedback form, a bug form and a place to ask questions. The links are at the top of the page.
- The local model for genres, sorting and series names is now Gemma 4 (the uncensored build), the same model that already reads the pictures. Before, two different models took turns on the graphics card, and each change cost loading time. If you chose a model yourself in Settings, your choice is kept.
- When a movie still has no story or no genres after the first sites, Idle Genre Re-scrape now asks the other sites too, one at a time in your priority order - also the specialised sites that are switched off for a normal scrape. It stops as soon as the movie has both. Settings > "Idle re-scrape: ask the other sites too" switches this off.
- Some sites (JavLibrary, MissAV, JavTrailers) only open through the Kuraya add-on in Edge or Chrome. When the browser is closed, Kuraya now opens it by itself and waits for the add-on, at most once every 5 minutes. Settings > "Open the browser when a site needs it" switches this off.
- Idle Genre Re-scrape waits while the browser add-on is not connected. Before, it went on, saved an empty result for each movie and marked the movie as done.
- When a movie has its subtitle as an .ass, .ssa or .vtt file next to the video, "Transcribe + Translate" now makes that text into the standard .srt subtitle instead of transcribing the sound. English text is ready at once; another language is translated. The original file is not changed.
- Movies that are not in the Inbox or the library (an imported folder somewhere else) now also get subtitles, last in line.
- A built-in or side subtitle is named by the language of most of its lines, so a few lines in another language no longer decide.
- A movie that was imported with only a title (no DVD-ID) is no longer searched for on websites by Idle Genre Re-scrape, Metadata Backfill or the Doctor Guard. No site can find such a movie, and the search rewrote its information file with wrong values.
- When any scrape saves a movie without a DVD-ID, its information file keeps what makes it title-only: the ID type, the original file name and where the title came from.
- A movie whose transcription failed once was marked "no speech" and never tried again, although it had normal sound. Now a failure is tried again, and the movie is only marked after 3 failures in a row. A finished subtitle clears the count.
- A built-in subtitle without a language label: Thai and Russian are now recognised by their letters, and text in Latin letters is only called English when it holds common English words. Otherwise the file is named as unknown, so it never counts as the movie's English subtitle.
- An .mkv with old sound (wmapro, wmav2) is now turned into .mp4: the picture is copied without loss and only the sound is converted. Before, the file stayed .mkv.
- An .mkv with old video (wmv, vc1) is now converted to .mp4 the same way a .wmv file is.
- An .mkv with built-in text subtitles: the subtitles are first saved as .srt files next to the movie (an existing subtitle file is never overwritten), then the movie becomes .mp4. A built-in track that is only an advert (a few lines with a web address) is not saved as a subtitle. Picture subtitles cannot be saved as .srt, so those files stay .mkv. The old .mkv goes to NMP_Trash as always.
- When you start the converter yourself, ticking another box in the Task Console no longer pauses it. Before, it was paused because the Converter box had no tick.
- When Auto pauses the converter, its card now says why ("Auto - the Converter box is off", "Auto - a Pre-Inbox run is active", "Auto - the PC is in use") instead of "Held by you".
- The converter now waits for subtitle work. While movies are being transcribed and translated, compression holds and shows "waiting for subtitles"; it starts by itself when the subtitle work is finished. A file that is already being compressed finishes first.
- Subtitles have fewer sound lines. When several lines in a row are only sounds (moans, breathing, kissing), the first one stays and the repeats are left out. Spoken lines are never removed. Subtitles you already have keep their sound lines until they are translated again.
- Local translation (used without a DeepSeek key, or when the balance is used up): a line the main model does not translate is now sent to the uncensored Gemma 4 model when it is installed. A refusal sentence from a model is never shown as a subtitle.
- The series view rebuilt itself about five times a second without end: it asked the AI to translate 5,401 series names again and again, got nothing back, threw its list away and built it again for all ~19,000 movies. That is why sorting felt slow and why pictures were slow to appear. Names that cannot be translated are now asked about once, and the view only rebuilds when translations really arrived.
- In the full file editor, a movie without fanart now has a "Create fanart…" button. Pick a frame of the video (5 suggested frames or a time slider), choose a picture file, or open a Google image search and paste the image address. The picture is saved as the movie's fanart; an existing fanart is never overwritten.

## 2.0.5-beta.40 — 2026-11-14 — Deleted movies leave the list, faster sorting, a shorter log
- **Everything since the last public version (2.0.5-beta.34):** this release covers 2.0.5-beta.35, 2.0.5-beta.36, 2.0.5-beta.37, 2.0.5-beta.38, 2.0.5-beta.39 and 2.0.5-beta.40. The points below sum it up.
- A movie you delete, or whose folder you move away in Windows, now leaves Kuraya's list at once. Before, it could stay until the next start, and a new download with the same folder name never got subtitles.
- Sorting the library by "Recently added" is instant (it took about half a second each time), and the actor list is built in about half the time.
- The log is about half as long: the browser extension's repeated reports are written once and then counted.
- Kuraya keeps a history of the moments it stopped responding, so the cause can be found.
- Kuraya is built with the newest small updates of the packages it uses (bug fixes only, no new features and no version-limit changes).
- Building the actor list (at start and after the library changes) now checks each name once instead of twice, so it takes about half as long. The list itself is the same.
- Sorting the library by "Recently added" took about half a second every time the grid was sorted again, and the window could not react meanwhile. It now takes a few milliseconds, with exactly the same order.
- Kuraya keeps a history of the moments it stopped responding, so they can be counted and their cause found (before, each start threw the old record away).
- The browser extension reports to Kuraya about every 90 seconds, and Kuraya wrote every report to the log - almost half of all log lines said the same thing again. Kuraya now writes a line only when something changed, plus one short "the extension is alive" line every 10 minutes. A cookie that did not change is no longer saved to disk again.
- A movie you deleted, or whose folder you moved somewhere else, could stay in Kuraya's list until the next start. Windows reports a folder that is moved away as a removed file, so Kuraya did not notice it was gone. The movie now leaves the list at once, both when you delete it in Kuraya and when the folder is moved away in Windows.
- Subtitles: a movie folder that no longer exists was put on the list of folders that are skipped for ever - a list meant only for a drive that does not answer. A new download with the same folder name then never got subtitles, and the log warned about the deleted movie once a minute. A folder that is gone is now simply left out, and the old list is cleaned of such folders at the next start.
- Packages updated: `cached_network_image` 4.0.6 → 4.0.7, `file_picker` 13.3.2 → 13.3.3, `image` 4.12.0 → 4.13.1.

## 2.0.5-beta.34 — 2026-11-13 — Delete only takes the movies you can see
- **Everything since the last public version (2.0.5-beta.20):** this release covers beta.21 to beta.34. The points below sum it up.
- New in Media Tools: **Import folder (no DVD-ID)**. Point it at a folder of loose movie files and every movie gets its own folder on the same drive, with its subtitles, the file name as title, the folder name as series and a cover picture taken from the movie itself (how far in is a setting, 30 % by default). You can first see a plan without anything being moved. Kuraya can also look each title up on japanfemdom.net and show you the posts it found - a match is only used when you click it.
- The video converter is much better: it works on up to three movies at the same time, checks free space before every file (and clears only its own old originals if a drive is short), stops early when a movie would not get smaller, and remembers files that do not shrink. The converter console shows what was found in a folder you add and why files were left out, and you can drop more folders in while a conversion is running. Old RealMedia and WMV files, also ones with several video tracks, are now handled.
- Moving several movies to another drive no longer leaves each one behind in the list at its old place, so the sizes you see stay right.
- The Android remote: panels that slide up now end above Android's own bottom bar, so everything in them can be reached.
- Kuraya is built with a newer Flutter, and a folder path that is too long for Windows now gives a clear error instead of a crash. Help -> Packages used lists every package Kuraya is built with and what it does.
- A movie you selected earlier no longer comes along when a filter hides it. Before, choosing three movies to delete often showed a fourth in the list: one still selected from before, hidden by a filter such as Flags. Now a selection only holds movies shown in the grid, and the log says which hidden ones were let go.
- New button in Media Tools: **Import folder (no DVD-ID)**. Point it at a folder of loose movie files and every movie gets its own folder on the same drive, with its subtitles, the file name as title, the folder name as series and a cover picture taken from the movie itself (how far in is a setting, 30 % by default). You can first see a plan without anything being moved.
- Optionally Kuraya looks each title up on japanfemdom.net and shows you the posts it found, with cover, file name, size and length. A match is only used when you click it.
- Moving several movies to another drive left each one behind in the list at its OLD place as well. In that view they counted as 0 GB, so after moving 100 GB from K: to D: the next selection on K: showed the wrong amount. A multi-movie move now takes the old place out of the list at once, and when a folder disappears the list always drops it, even if the database already had.
- Converter: in a folder you add, RealMedia files (.rm, .rmvb) and a dozen other old video types counted as "not a video" and were left out, although the library pass converts them. They are now included, and so are .ram files that are really whole RealMedia movies (a .ram that is only a link is still left out).
- Remote: Android's own bottom bar (back / home) covered the bottom of every panel that slides up, so for example the Tube sites could not be ticked or unticked. Every such panel now ends above that bar, and the Tube filter panel scrolls when it does not fit (remote 2.0.5-beta.4).
- Converter: some old WMV files hold several video tracks of which only one has the picture. The converter always took the first track, so the new file had sound but no picture and was thrown away by the final check. It now uses the track that holds the picture.
- Converter: a file from a folder you add that turns out not to get smaller is now remembered. When you add the folder again it is left out (the folder report says how many), so the converter no longer spends 10-15 minutes re-trying the same files. A file you drop on its own is still tried.
- Converter: when a CPU helper had to wait for the graphics card, its job could run with the GPU lane's settings. Two old WMV/AVI files were wrongly marked as failed, and one movie was fully converted and then thrown away (it will be converted again). Each job now always runs as the lane that started it. The helpers also re-encode old WMV/AVI files themselves instead of waiting for the graphics card, keep working while the GPU lane re-encodes one, and a file the graphics card cannot unpack is tried once more with the processor unpacking it.
- The video converter now works on up to three movies at the same time: one on the graphics card as before, and two more where the processor unpacks the video and the graphics card still encodes it. Measured on a 1080p movie: 31.4x realtime instead of 17.9x - about 75 % faster. The number of extra jobs is a setting ("Converter: extra CPU jobs", 0-2). Every movie gets the same checks as before.
- The converter no longer encodes a whole movie only to find it would not be smaller: it now stops as soon as that is clear (from 15 % in) and skips the file, and its estimate before starting knows that an HEVC or AV1 file shrinks much less than an H.264 one.
- Converter console: after you choose or drop folders, a window shows each folder's full path, how many subfolders and files were searched, the videos (and GB) per subfolder, and what was left out and why - not a video (by file type), already in the list, a folder that could not be read, unfinished downloads, or "the folder is empty". Nothing is added until you press "Queue N video(s)".
- "Convert dropped" now works while a conversion is running: the running job does the dropped files right after the file it is on, then goes on with its own work. Before, the button was greyed out and the files just waited. If the run ends first, the dropped files start by themselves.
- The converter checks free space before every file, both where it encodes (C:) and on the movie's drive. When a drive is short, it deletes only its own old originals from NMP_Trash, oldest first; everything else in NMP_Trash keeps the 30-day rule. If there is still not enough room, the file is skipped and the log says so - a compress never runs a drive full.
- Converter console: "Choose folder…" picks any folder, also outside the library, and queues every video in it and its subfolders for compressing, in alphabetical order. You can also drag several folders in at once. The button is there while a conversion runs too; press "Convert dropped" when it is done. The originals go to NMP_Trash on the same drive, as before.
- Kuraya is built with Flutter 3.47.9. A folder path that is too long for Windows now gives a clear error instead of a crash.
- Three build packages are updated (objective_c, code_assets, native_toolchain_c).
- "Coming in the next version" starts empty again at every public release.
- Help -> Packages used shows every package Kuraya is built with, what it does and its version history. The README and the website link to it too.
- Packages updated: `objective_c` 9.6.2 → 9.6.3.

## 2.0.5-beta.20 — 2026-11-07 — tray icon, closing finishes the current movie, one search rule, fewer freezes
- The extra "anime-whisper transcribe" box no longer appears next to a transcribe job.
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
- Transcribe + Translate from the right-click menu now shows one box in the Task Console instead of one for the batch and one for the movie.
- Scraping no longer starts transcribing by itself. New movies wait until Transcribe or Auto is switched on in the Task Console.
- The tray packages are updated; the new version fixes tray icons when Kuraya runs as administrator.
- New: docs/PACKAGES.md lists every package, what it does and its version history.
- Removed the package `process`, which nothing used.
- 11 Flutter packages updated, including the ones that keep the PC awake and check the network connection.
- Quit no longer waits forever: the background subtitle watcher counted as a running program, so Kuraya never closed by itself.
- Automatic Inbox scrapes start as soon as the machine is idle instead of always waiting 5 minutes.
- Kuraya starts maximized instead of in a half-size window.
- The Media Tools header no longer overflows in a narrow window.
- Quit and the X button now show at once what Kuraya is finishing, instead of showing nothing until you pressed Quit a second time.
- The tray menu has a Scan menu: full library scan, library sync, process inbox, metadata backfill and Doctor. 'Start Scanning' only ever started the metadata backfill.
- Scraper Status in the tray and the status icon on the toolbar now open the Scraper tab; they did nothing.
- Clicking the tray icon brings back a minimized window. The tray menu shows how many jobs are running instead of 'Idle' while a job runs.
- Detach from Tray no longer makes the X button close Kuraya without asking and cut off the movie in progress.
- The tray menu showed 'Server: stopped' and an old list status for the whole session; it is now rebuilt from the live state every time you open it.
- Closing Kuraya (the X button or Quit in the tray menu) no longer cuts off Whisper, ffmpeg or the other helper programs. Every running job finishes the movie it is working on, then Kuraya closes by itself. While it waits the window hides to the tray; the tray menu and a small status window show what is left, and **Quit now** stops everything at once.
- Kuraya now shows its icon in the system tray (next to the clock) with a right-click menu; before, the tray code existed but was never started. Closing with the X still asks before quitting.
- Tray icon library updated to 0.8.3: the icon keeps working when Kuraya runs as administrator.
- The window no longer freezes (a measured 11 seconds) while Kuraya updates a movie folder that another tool is busy writing to: the folder check now reads the disk without holding the window.
- Male actors no longer show a woman's photo in the scraper: three old wrong photos were moved to the quarantine folder.
- Startup no longer freezes the window for several seconds when the year/date check runs (it read hundreds of files in one go); the freeze report now also lists what ran just before a stall.
- Actor photo scraper: while Warashi is down, the "source was unreachable" line is shown once at the start instead of for every actress.
- The faint Kuraya logo is now the background of Settings, Media Tools, Tube Search and the Local & LAN browser too, not only the main screen
- Help → What every button does: the full list is now a manual with 12 chapters in the order you meet them in Kuraya (Getting started, Main screen, a movie, Inbox, Scraping, ... Settings), with the names you see on screen
- Task Console: Actor Photos & Bios is now a box like the others. Tick it to fetch photos and bios for the actors waiting in the queue, untick it to stop; nothing in the queue is lost. The actors of the movie open in the scraper window still get their photos straight away
- Actor photos: when a photo site cannot be reached (Warashi has been down since late October), an actress is no longer marked 'no photo found' - she is tried again later instead of being given up on
- Actor photos: javmodel.com is a new source for photos and bios (birthday, height, measurements, blood type, Japanese name) while Warashi is down. Its photos now carry the javmodel label, and the Scraping Stopped box lists what this run found per site instead of the photos already on disk
- Sort By Badge Letters: "N - Missing NMP" listed almost the whole library (18954 of 18982) and "F - Missing Fanart" listed movies whose cards show fanart. The filters now use the same rule as the letters on the card
- The cause is fixed too: the library scan, moves, renames and edits no longer forget whether a movie has its NMP, fanart and poster files. One Scan Library brings the existing movies right
- Same kind of fixes found in a check: re-scraping an inbox movie with a new DVD-ID no longer moves it out of the inbox; the Chinese/Japanese/English burned-subs filters no longer show old numbers after a Pre-Inbox run; the T/E/D filters read the same subtitle files as the letters on the card
- "F - Missing Fanart" listed every inbox movie: the inbox scan, the single-movie rescan and the edit windows set only the NMP flag. They now set fanart and poster too, and the check that guards this now demands all three
- Help -> Report a problem and the README now point to a "Coming in the next version" page, so you can see whether a problem you found is already fixed before you report it (#2166/#2167)
- After this update Kuraya runs ONE full library scan at the first start, so every movie information file is read again and the movie flags (NMP, fanart, poster) are right at once. The background sync no longer runs at the same time as a full scan
- A picture you set as fanart in the file editor stays fanart: a tall (portrait) picture named -fanart was renamed -poster at the next save because the program judged by its shape. The name now wins
- Edit genres (g1-g4): picture-quality words like HD-1080p, HD-720p or 4K are no longer shown as genres and no longer fill a g1-g4 box
- Edit several movies: press a DVD-ID in the right column to see that movie's pictures and say which one is the fanart and which is the poster
- Actor photos: the "Scraping Stopped" box now lists what the run found per site also when you press Stop yourself (it said "none")
- Actor photos: XCITY is a new source for photos and bios (birthday, height, size, blood type); it finds her under either name order
- A woman with a photo is no longer shown as "MALE ACTOR" just because another person with the same one-word name (Maki) was once listed as a man
- Actor photo window: the list of sources now names every source that is used (javmodel, XCITY and DMM were missing), and their photos get their own coloured label
- Actor photo window: names on the photo cards start with a capital letter again (Aihara Reno, not aihara reno)
- Actor photos: the scraper remembers which actresses it has already run through the sites and skips them for 3 days, so a second start no longer begins with the same list again. Actresses tried while Warashi was down are tried again when it is back
- Actor photos: XCITY's grey "No Image" picture is no longer saved as a photo
- Phone remote: the inbox no longer shows every movie as missing subtitles - the subtitle files of each inbox movie are now recorded and sent to the phone (after the first start the app reads the library once more)
- Actor photos: the summary at the end of a run now also lists JavModel and XCITY
- The phone remote: removed an error at start-up ("Zone mismatch") and moved to the new Android build system
- Behind the scenes: 194 unused functions removed, the freeze watchdog names more causes, and the README download sentence follows the release version (#2143/#2147/#2154)
- Packages updated: `cnativeapi` 0.5.2 → 0.5.10, `nativeapi` 0.5.2 → 0.5.10, `nativeapi_flutter` 0.5.2 → 0.5.10.
- Packages updated: `connectivity_plus` 7.3.1 → 7.3.2, `dbus` 0.7.15 → 0.8.0, `wakelock_plus` 1.8.0 → 1.8.2.

## 2.0.5-beta.6 — 2026-11-03 — fewer freezes, one search rule and look for every search box, fixes found while cleaning up
- Movie Sorter: the Synonyms and Blacklist tabs now say they come ready-made and when you would change them
- Searching for several names with a comma (for example two actresses) now works everywhere; names stored with an underscore were not found once a comma was typed
- Every search box in Kuraya now follows the same rule: space = all words, comma = any of them. Before, about fifteen boxes (Settings, Movie Sorter, blacklists, the actors view and more) each searched their own way. New Releases' actress search takes several names with a comma
- Every search box also looks the same now: same colours in every theme, a clear (x) button as soon as you type, and a short note saying what space and comma do - hover the magnifier for the full explanation
- The PC no longer freezes for several seconds when the phone remote refreshes its movie list - the list is now built from what Kuraya already knows instead of looking into every movie folder
- The "Clean Cache" toolbar button (the bin with a clock) no longer freezes Kuraya for about 12 seconds - it checks the folders in the background
- Pressing play on the phone remote no longer freezes the PC for several seconds when the movie's drive has to wake up
- "Remove actor from all files" works again - it could not find the movie files after the folder rename, so nothing was removed
- Settings: every API key field has a button that opens the page where you create or change the key
- Genre Location Review: the "I understand" box before moving folders can be ticked again - before, Apply never became active when folders had to move

## 2.0.5-beta.5 — 2026-11-02 — a thank-you note for new users, lists no longer forgotten at restart, download buttons on the newest version
- The download buttons on the website and in the README pointed to an old version (2.0.5-beta.1); they now point to the newest one
- The Movie Sorter in the public edition now shows only the sort itself; the maintenance buttons (merge videos, duplicate finder, AI folder suggestions, reload from files) are only in the full edition
- The README now also describes the Tube browser
- Media Tools > Actor Photos shows "Loading actor photos…" instead of a blank page while it reads your photos
- "Scrape new" in Media Tools now always uses this install's own settings, so it no longer looks in an old Kuraya folder and finds 0 movies
- Kuraya no longer forgets some lists when it restarts: the Doctor's list of folders it has already checked (so it no longer re-checks every folder at each start), the subtitle lists, and the Pre-Inbox duplicate decisions you had not answered yet
- Actor alias notes and the male-actor list are kept in the right folder again; what was saved in the wrong place is merged in, nothing is deleted
- New installs now get a short thank-you note after the setup window, with a button to share feedback on GitHub

## 2.0.5-beta.4 — 2026-11-01 — security: the scripts Kuraya ships cannot be changed
- Kuraya now checks every script it comes with before it starts it. A script that has been edited, or a different script chosen in Settings, is not started - Kuraya says which file and asks you to install Kuraya again. Online download code is no longer in the public edition's scripts
- A security update can no longer be skipped in the update window; it is offered at every start until it is installed
- A Caribbeancom file named like 'Caribbean-071525-001-FHD' is now recognised as 071525-001, so the scrapers find it without renaming (a quality tag like FHD or 1080p after the number is ignored)
- Every release now checks the app's software packages for security warnings and available updates; 8 packages were updated, 3 are held back on purpose
- Also new since the last public version (2.0.5-beta.1) - details in the 2.0.5-beta.2 and beta.3 sections below:
- The actor photo face check works again (it stopped with an error on names with special letters like ū).
- Merge Videos finds parts in subfolders and parts named "Movie (1)", "Movie (2)" or "Title A / B / C"; a new tick box keeps the original parts, and removed parts go to NMP_Trash instead of being deleted.
- "Recently Added" shows what you just added again, and NMP_Trash is only emptied by age (30 days by default), never by size.
- Pre-Inbox: two files that are parts of one movie open the merge window instead of showing as duplicates.
- Every search tab remembers your searches (click a chip to search again).
- Stop in the Task Console really stops background transcribing; the Rinryu scraper reads Team Rinryu's new website.
- Scraper and Edit window: a "use for others" button for the four folder words, one Save & close button, and the folder each card will really use is shown.
- Settings > Scrapers shows each scraper's website address with copy and open buttons.
- The actor photo face check no longer stops with an error when an actress name has a special letter (like ū); it ran every 2.5 minutes and failed every time. A test now also guards which scrapers the public edition may contain
- Settings > Scraping > Scrapers: every scraper row now shows its website address as text you can mark, with a copy button and an open-in-browser button
- Merge Videos also looks in subfolders (up to 3 levels) and understands names like "The Cane Bet A - …", "B - …", "C - …"
- Merge Videos: new tick box "Keep the original parts" - make only the new joined file. When it is off, the parts are now moved to NMP_Trash instead of being deleted for good
- Merge Videos now also finds parts named like "Movie (1)", "Movie (2)" … (including .rm files). Windows copies of one file ("Movie.mp4" + "Movie (1).mp4") are never offered for merging
- "Recently Added" again shows what you just added: a new movie's date added is now the day it enters Kuraya, not the date stored in the downloaded file (which was often years old). Tonight's movies that got an old date were set to today
- NMP_Trash is no longer emptied because of its size - only folders older than the days you set (30 by default) are deleted. The size limit could delete today's removed files minutes after they were put there; the "NMP_Trash maximum size" setting is gone
- Pre-Inbox: two files that are parts of one movie (XRW-813A + XRW-813B, Part 1/2, CD1/CD2) are no longer shown as duplicates - the usual merge dialog opens by itself so you can join them into one file or keep them together in one folder. It also finds a part that is already in its own folder, and the "one folder" choice now works in the Pre-Inbox
- Search history in every search tab: Find Links and Western now remember your searches like the other tabs. A row of chips under the search box - click one to search again, the pencil puts it in the box to change it, x forgets it. Long ID lists show as e.g. "BP-55, DD-202 … (38)", and the tooltip shows the whole list and when you searched it
- Transcribe (background): pressing Stop in the Task Console now really stops. The movie being transcribed finishes, but no new movie starts afterwards - freshly scraped movies used to restart it a few seconds later
- Rinryu scraper: Team Rinryu rebuilt their website and the old shop it read from is down. The scraper now reads the new site first (exact DVD-ID match, title, story and cover) and only falls back to the old shop
- Scraper: a new "use for others" button next to the four folder words (g1-g4). It opens a list of the other movies in the scrape; you tick only the ones that should get the same words (none are ticked at the start)
- Edit window: under each movie you now see the folder the card will really use, and a g1-g4 box turns red when the sorting rules will not use your word (with the reason, e.g. "Human-Toilet is a g2 word, not g3") or orange when it is sorted under its agreed spelling
- Edit window: one Save & close button now saves the title, genres, maker, series and director together. Closing with unsaved changes asks first. When the selected movies have different makers (or series, director), each current value is shown as a button - click it to use it for all of them. Each movie row in the genres has a new button that copies its four words to the other movies
- New Releases and all searches now use one site choice. Pick the sites once and every tab follows; the choice is remembered when you restart. Upgrades is its own tab now, and Flagged is a small switch next to the sites
- Turning burned-in subtitles into soft subtitles now keeps running when you close the window. It shows in the Task Console with Pause, Resume and Stop
- Android remote: Setup can now open Windows Firewall for the remote on your home network, so "Find my PC" works at once. Already installed? Settings > Network > the shield button does the same
- Duplicate-picture finder: files you remove are now moved to NMP_Trash instead of being deleted for good, so a wrong tick can be undone
- Actress photos: an actress Warashi does not know now costs 8 seconds instead of 20
- Smaller app: three packages that were never used are removed (video_player, synchronized, cupertino_icons)
- New setting 'Keep the PC awake while Kuraya runs' (on by default): Windows does not put the PC to sleep while Kuraya is open, so the Android remote can always stream, also away from home. The screen can still turn off
- Translation dictionary cleaned: every Japanese word now has one English translation, the most specific one (95 words changed, for example 輪姦 is "Gang Rape" again instead of "Gang")
- Fixed: the Subtitle delay slider in the Tube player now really moves the subtitles, and it is remembered
- Fixed: the New Releases taste filter switch is remembered after a restart
- Fixed: scraper priority is used everywhere, also for scrapers whose priority was never changed
- Fixed: Undo and a few background jobs now report a failure instead of stopping silently
- Settings: about 60 settings that could only be changed by editing a file are now in Settings and can be found with the search (for example NMP_Trash size, the local AI models, the subtitle translator, automatic jobs and tool paths). The search also finds advanced settings now
- Settings > Network shows whether the Android remote can be used away from home: Tailscale running (with the address to use), installed but not connected, or not installed with a download link
- Android remote: new option 'Use away from home (Tailscale)'. With the free Tailscale app on the PC and the phone, the remote also works outside your home; at home it keeps using the Wi-Fi, away it switches by itself. Off by default

## 2.0.5-beta.1 — 2026-10-24
- In short: every long job in the Task Console can be paused, resumed and stopped; every page, dialog and button follows the chosen theme; text in windows can be marked and copied; the video converter keeps its originals in NMP_Trash and leaves its end result on screen; the scraper shows the whole cover; many Upgrades, subtitle and Pre-Inbox fixes. Everything is listed below.
- New: **Kuraya Remote for Windows** - the same remote as on Android, for a laptop (unzip and start Kuraya_Remote.exe). Both remotes now start without a default PC address, and the remote's file browser uses the address you entered instead of a fixed one
- Actor photos & bios: Stop now always stops the job, also when the download of one actor hangs. A job that makes no progress for 20 minutes is stopped by itself and the remaining actors carry on
- Video converter: the original file is now moved to NMP_Trash (a dated folder on the same drive) after it has been replaced by the smaller version, instead of being deleted for good
- Video converter: when a run finishes, the result (how many were converted, skipped, failed and how much space was saved) now stays on screen until you close it. A later automatic run can no longer wipe it
- Scraper: the cover preview in the left panel now fits the picture, so a full DVD cover is shown whole. The Play button is a small chip on the picture instead of its own row
- Each scraper now has a link to its website, in the scraper list before scraping and in Settings, so you can open the site in your browser when its tab has disappeared or the site wants a check.
- Pre-Inbox: a movie whose title the content filter excludes from subtitles no longer gets stuck in the Pre-Inbox; it moves on to the Inbox without a subtitle.
- Guide and README: a yes/no comparison of the Pre-Inbox and putting files straight into the Inbox, and why the Pre-Inbox is worth using. Corrected: the Pre-Inbox no longer makes the subtitle before the movie moves on (it is made in the background in the Inbox), and it checks whether this file is censored, not whether an uncensored version exists.
- Pre-Inbox: the middle panel now follows the movie that is being worked on, also after a loose file was moved into its own folder or when the movie arrived after the window was opened.
- Combine (burn subtitles from a hardsub copy into the uncensored copy) is now safe: it checks for free space first, keeps the original library video on the same drive (fast, no big copy), puts everything back and tells you if a step fails, and sends replaced files to the trash folder instead of deleting them.
- Fixed: exporting series paths to CSV no longer crashes when the file is open in Excel (it says so instead); a locked temporary file no longer stops a whole video-conversion run; Stop in the movie scraper no longer throws when its stop file cannot be written.
- Themes: all of Flutter's own buttons, dialogs, menus, input fields, chips, tabs and switches now follow the chosen theme in one consistent style (flex_color_scheme). Fixed: the right-click menu stayed dark in Picasa Light, so its text could not be read.
- Themes are now easy to add or change: every colour of a theme (pages, panels, text, buttons, movie cards, toolbar) lives in one list, and a new theme shows up in the theme picker and Settings automatically.
- Themes, step 1: the right-click menus and their dialogs (rename, move, delete confirmation, multi-part files) now follow the chosen theme instead of fixed colours.
- Every job in the Task Console can now be paused and resumed, not only stopped: series move, sort to V2, folder move, genre rename, long-path fix, background translation, repair scan, short titles, loose movies to Pre-Inbox and actor photo top-up. Pause always waits until the current movie is finished.
- Transcribe + Translate batches and 'Bake translations' over the whole library can now be paused, resumed and stopped from the Task Console.
- Fixed: Stop in the Task Console now stops a Transcribe + Translate batch. The batch has its own card; Stop lets the current movie finish and then ends the batch.
- Every bulk job (right-click on several movies, bulk scraping) now runs in alphabetical ID order, with numbers in natural order (ABP-2 before ABP-10).
- Subtitle content filter: the 'transcribe then translate' path now checks the movie's genres and series too, not only the file name, so every path follows the same rule.
- Local subtitle translation now prefers gemma4:12b (about twice as fast, same quality and wording in tests); the previous Gemma 4 model is used when it is not installed.
- Text in dialogs and windows can now be marked with the mouse and copied (Ctrl+C), like in any Windows program. The movie grid and the very large result windows are left out on purpose (an app-wide selection froze the app).
- Movie Details: the texts (title, ID, actress names, rows) can now be selected with the mouse and copied.
- The subtitle fit check now covers the whole library (not only uncensored) and keeps running in the background: a movie whose folder changes (new video or subtitle) is checked again a few minutes later.
- New right-click entry for several movies: 'Subtitle does not fit - make a new one'. The old subtitle files are set aside (renamed .misfit, not deleted) and a new subtitle is made from the movie's own sound. Downloaded or extracted English subtitles are never touched.
- Fixed: Start in the actor photo scraper closed its window at once (it looked for the actor list in an old cache folder). Background actor photos are now also saved in the real cache folder.
- Fixed: after replacing a movie with an uncensored copy, the movie could lose its UNCENSORED banner a few seconds later, because a background update wrote back an old copy of the movie info. It now checks that the file did not change in the meantime.
- New one-time background check of uncensored movies: does the English subtitle still fit the video? Movies where the subtitle ends after the video, or before 70 % of it, show under the filter 'S - Subtitle may not fit (uncensored)'. Nothing is changed automatically.
- Replace keeping the library name: the old movie's subtitle is now checked against the new video. Same length keeps it, a shifted start is retimed, a different cut parks it as .old so a fresh one is made.
- Uncensored scrape: when the normal sites have nothing, it now also checks JavGuru MR, JavLibrary, MissAV and Sukebei, the same way as the favorites check in Upgrades, so it no longer reports 'no results' for movies that are findable there.
- Uncensored search: a movie searched without finding anything is searched again after 7 days (new releases and links appear); movies where one was found stay marked as searched.
- Downloads: when fetching links for an uncensored copy, JavGuru is now tried first (its MR posts have Rapidgator links), then MissAV, then JavLibrary.
- Upgrades: movies that arrived after the last full load (for example just moved into the Inbox) now count as owned and censored right away, so a favorite you just added is included in the favorites check.
- Upgrades: a MissAV page only counts as an uncensored copy when the movie ID is in the page's title; before, MissAV's "not found" page (which also contains the ID) produced false finds such as the Chinese spanking videos. Press Reset on the Upgrades tab to clear earlier false finds.
- Upgrades, Favorites only: a movie that was already on screen is now recognised when it is found again (before, the search carried on to the next source), and every checked favorite writes one log line saying where it was found or that nothing was found.
- Upgrades, Favorites only: the limit now counts the favorites checked in this run; before, the 48 upgrades already on screen used it up and the search stopped after about 28 favorites.
- Upgrades, Favorites only: JavLibrary is checked too - after the two JavGuru sections and before MissAV - for uncensored / MR RapidGator links that users post in its comments.
- Upgrades, Favorites only: JavGuru is searched inside its sections - first "Decensored (MR)", then "English subbed".
- Upgrades, Favorites only: every favorite is now checked by itself, in this order: JavGuru MR section, JavGuru Subs section, MissAV, Sukebei - stopping at the first find. JavGuru first because it always has the download link. When JavGuru refuses Kuraya's own request, its search page is read through the browser.
- Browser extension 1.7.20: a normal page that only carries Cloudflare's background script is no longer taken for a "verify you are human" page (MissAV list page 3 was thrown away every time).
- Upgrades: JavGuru answers "too many requests" to the app's own request but works fine in the browser, so its list pages are now fetched through the browser when that happens.
- Upgrades: with "RG only" on, SexTB (Nitroflare only) is skipped in the upgrade search too.
- Upgrades search no longer gives up on a busy or blocked site: JavGuru "too many requests" and server errors are retried after 20 s, 60 s and 120 s (or the wait the site asks for), MissAV and SexTB pages behind Cloudflare are retried twice with a longer wait; the status line counts down the wait and Cancel still works.
- Upgrades: when a source could not be checked (JavGuru busy with "too many requests", MissAV timing out behind Cloudflare, SexTB errors), the result line now says so, e.g. "NOT checked this time: JavGuru (too many requests), MissAV (timed out) - try again later".
- The Sukebei upgrade search now accepts exactly the same uncensored markers as Kuraya's filename list (MR, Reducing Mosaic, uncensored, leak, 無修正, 破壊 …), from one shared list, and checks only the torrent's name.
- "-MR" and "Reducing Mosaic" count as uncensored in one shared rule, protected by an automatic check so it cannot be changed by mistake again.
- Fixed: the one-time subtitle index pass of the previous build rebuilt each movie without its "has NMP / fanart / poster" flags, so cards showed the NMP as missing. The pass now keeps the flags, runs again once (about 3 minutes after start, when nothing else is busy) and restores them from each movie folder.
- Sukebei search for uncensored versions: "[Reducing Mosaic]" (MR) torrents are offered again; they count as uncensored in this library, as before (#2026, undoes #2024).
- Upgrades tab: a live countdown above the controls, for example "300 favorites can be upgraded · checked 120 · found 5 · not found 115 · 180 left to check".
- Upgrades tab: one plain sentence above the controls says what is being checked (favorites or all movies), how many can be upgraded and how many upgrades were found; the progress counter now counts inside that choice (not all 18,637 movies); and the same movie no longer shows as two Sukebei cards.
- New Releases, Upgrades tab: a "Favorites only" switch next to the limit. It shows only your favorites in the list at once (the other found upgrades stay saved) and makes the next search check only your favorites.
- Subtitles made by the local model are named .Gemma4.EN.srt; existing .DeepSeek.EN.srt files keep their name, and both count as the finished English subtitle everywhere. If DeepSeek has no key or its balance runs out, the movie is translated locally instead of getting no subtitle.
- The library cache now stores each movie's subtitle names (before, about 98 % of movies looked like they had no subtitle to the filters and the Task Console counts). New scans store them, and a one-time background pass fills the existing movies when nothing else is busy.
- The subtitle line in the Task Console now names the queue it is checking (Inbox or library) and always shows both queues, for example "Inbox 0 · Library 18,546 left", so the Inbox no longer looks forgotten.
- "Open in Subtitle Edit" now uses the Subtitle Edit 5 portable folder in the Kuraya tools folder by default.
- czkawka (duplicate and broken-file finder) now lives in the Kuraya tools folder like the other tools, so it finds FFmpeg next to it; the default path is {tools}\czkawka_cli.exe.
- The public edition translates subtitles with local AI (Ollama, Gemma 4 when installed) and no longer has any DeepSeek setting; the guide, README and website say so.
- Subtitle translation keeps using DeepSeek until the account balance is gone: a timeout or network error is retried (5 s, 15 s, 40 s) instead of switching to the local model; only an empty balance, a missing key or three failed retries use the local model.
- When DeepSeek is off or fails, the local translation (now Gemma 4) uses the same intimate style: kissing, licking and breathing sounds become natural English sound words, with a glossary taken from the real translations.
- The local AI model is now Qwen 3.5 (9B): faster and smaller than the old Qwen 3 14B, and it follows the answer format better in the genre test.
- Right-click menu: hover a group (Names & Info, Get Info, Flags ...) and its functions open at the side at once, no click needed.
- Add to Series now also sets the movie's series name and updates the library list at once, so the series viewer shows it straight away.
- Add to Series is now also in the right-click menu for several selected movies, and does everything in one step: series name, genres, and moving each folder to its new place (never the old Level1/Level2/Level3 layout).
- The browser extension no longer opens a second empty window when two sources start at the same moment, closes the blank start page of its window, and removes leftover empty scraper windows (extension 1.7.19).
- The browser extension no longer leaves old scraper windows and pages behind: every page it opens is marked, and any marked page that is not the one tab for its source is closed, in every window. Pages you open yourself are never touched (extension 1.7.18).
- Actress photos now come from more than one source automatically: in the background, in small batches and only when nothing else is busy, Kuraya checks JavDatabase, DMM and SexTB for actresses whose photos all came from one source and adds new photos next to the old ones without removing anything. Every new photo records which site it came from, and the repeated source names in the labels are fixed.
- In the scrape window, the sort-folder and genre pickers are greyed out until the scrape of that movie is done.
- The Pre-Inbox now recognises every video type Kuraya supports (for example .flv, .ts, .mpg, .webm); before, files like MLDO-044.flv were ignored.
- The README, the guide and the website now say clearly that every movie needs its DVD-ID in the file name, and that files with a normal text name are not recognised.
- Helper programs (the subtitle watcher, OCR, transcription, repair checks) now close together with Kuraya even when it is stopped abruptly, so no PowerShell windows are left running.
- The right-click menu is regrouped by purpose: Names & Info, Get Info (Scrape), Subtitles, Flags, Move & Sort, Downloads & Upgrades, Video & Repair and a new Whole Library group; Find Replacement (No Sound) now sits under Downloads & Upgrades.
- New right-click entry "Find Uncensored - choose movies": search your favorites, what the grid shows, or the whole library, and skip movies that already have an uncensored version.
- With Rapidgator-only on, SexTB and EroAsia (which only have Nitroflare) are no longer searched at all.
- Find Replacement (No Sound) now searches every source the app knows (it was missing SexTB and EroAsia) and its status text names them all.
- Find Replacement (No Sound) is now also available when several movies are selected; it goes through them one at a time and you can stop at any point.
- Right-clicking several movies now also offers Repair Video, Tag for Ad-Removal and Unlock Genres for all of them at once.
- Sorted folders no longer repeat the same genre twice in one path, no longer get a performer name glued to a genre (Slut-Yui, Married-Woman-Mio), and no longer use generic words like Actor / Actress as genre folders.
- The repair scan now also checks that each movie's length fits its file size, so files with a wrong length in the header are sent to repair before they are compressed.
- The repair scan now only checks that each movie can start (a quick header check) instead of decoding every movie fully, so it finishes in minutes instead of many hours.
- The repair scan now shows an estimated percentage and time left in the Task Console.
- Stopping the repair scan now also stops the video checkers it started, so nothing keeps running in the background.
- The repair scan (broken videos) can now be paused and resumed from the Task Console, and shows how long it has been running.
- The converter now also waits for the broken-video scan to finish, then for all the repairs it finds, before it compresses or remuxes anything.
- The converter (compressing and remuxing) now always waits for the video repair to finish first, and starts the repair itself when files are waiting for it.
- The converter window no longer starts a new movie on the previous movie's full green bar.
- R18.dev now really counts with the priority you set (it was treated as last, so its title was never picked first); the automatic title/field pick now knows every scraper in the priority list.
- The browser helper no longer keeps a tab open on SexTB, so its ads stop opening new pages; SexTB is read without a browser tab instead. Reload the extension (version 1.7.17).
- Fixed a rare loss of a movie's info file when two things updated the same folder at the same moment (for example while converting many fanarts to posters).
- Poster view: a movie that has its poster file but no poster tag in its info file no longer shows the red NEEDS SCRAPING tile; the card now finds the poster the same way the green P badge does.
- The movie grid no longer freezes for 10+ seconds: the Folder dropdown listed every folder of the library (about 21,000); it now shows the 300 biggest makers, and deeper folders are reached through "show this maker's catalogue".
- Changes made while Kuraya was closed are picked up quietly a few minutes after start by checking folder times, instead of reading through the drives.
- The background health check no longer goes through the whole library over and over: it does one full check a day and otherwise only checks folders that changed, so the drives can rest.
- The app no longer freezes when the subtitle work starts: finding movies that still need an English translation now uses the library cache instead of reading every subtitle file on all drives.
- Actress photo search also reads the "Alias" line of her JAV-GURU page, so a woman who works under several names gets her photos found under all of them.
- The Android remote now shows the actress photo you picked as the main one, not just the first photo found.
- In Actor Details "Blood Type:" now stays on one line.
- On the Android remote, a male actor without a photo now shows a grey picture saying "MALE ACTOR" instead of an empty person icon.
- In the scraping window every actress photo now shows the site it came from, and male actors (listed by JAV-GURU under "Actor") get a big blue "MALE ACTOR" line and no photo search.
- Actress photo search now also looks for the second name JavLibrary lists in brackets, for example "Aida Asuka (Takashima Yuika)", so actresses who work under two names get their photos.
- Scraping now also makes the poster: after you press Apply, Kuraya cuts the poster from the fanart you chose, in the background like the actress photos. A newly chosen fanart replaces the old poster.
- The program icon now fills its square in the taskbar like other apps.
- Scan Library now notices movie files that lie loose in a library folder (Kuraya only reads movies that are in their own folder). It lists them and offers to move the ones with a DVD-ID in the name to the Pre-Inbox, where they are checked, scraped, renamed and filed as usual. Files without a DVD-ID stay where they are. Nothing is overwritten.
- A file name with a website glued in front with "@" (like hhd800.com@IPX-177.mp4) now gives the right DVD-ID (IPX-177) instead of the site name.

## 2.0.4-beta.1 — 2026-10-18 — face-checked actor photos, no more freezes in the scraper and Refill Missing, black theme
- Also in this release: everything from the test versions 2.0.3-beta.5 to 2.0.3-beta.10 (fewer hiccups while subtitles are queued, smoother remote streaming, you choose how much videos are compressed, do not download what you deleted before, less freezing while the video converter scans, the scraper window no longer holds back the mouse).
- Scraper priority is now one small panel with everything visible; drag to reorder, so a number can only be used by one scraper.
- When Pre-Inbox is finished it just closes; it no longer opens the scraping window by itself.
- The app no longer walks all drives once a day to double-check owned movies; it trusts the cache and the folder watcher.
- Deleting a movie now first stops any transcription, translation or conversion working on it, then deletes.
- A movie whose file name contains an "&" (stored as &amp; in the info file) no longer shows NEEDS SCRAPING by mistake.
- Right-click → Edit → "Check & Fix Names + Info to Standard" is back: checks and fixes the folder and file names, the subtitle names and the info file of the selected movies against all the rules, and asks before renaming.. It now also checks the content of the info file (.nmp) and lists what is wrong before it rewrites it: junk in the title, missing year or maker, more than 6 genres, blacklisted genres, not-allowed actor names, a wrong DVD-ID, old tags
- "Move by amount" (green button in the toolbar): choose how many GB or movies to move and where from (the whole view or one drive); Kuraya selects them from the top of the grid and asks for the destination. No need to select first.
- Selection limit: a new toolbar button lets you set, BEFORE you select, the most movies or the most GB you can select; selecting (click, Shift-click, Select all) stops at the limit. Handy for moving a set amount between drives.
- Moving several movies to another folder or drive now asks how much: all of them, only the first N movies, or up to a number of GB.
- New Releases: movies you tick in one tab are kept when you go to another tab (New, Upgrades, Keywords, Similar, Actress ...); the selections are merged, not thrown away.
- minnano-av.com (the Japanese actress database) is now a standard actor source: aliases (stage names), birth date and Japanese name are saved per actress, and two names with the same minnano-av id are noted as one woman.
- Less drive reading: the actor photo list is rebuilt only when the photo folder really changed, and the folder watcher now tells the background subtitle scan and the photo list when something really changed, so unchanged folders are never read again; the actor list refresh is limited to every 5 minutes. This removes the spinning-mouse stalls.
- Face check now also catches the same photo saved twice at a different size or with a white border (20 more found in the first run).
- A photo that shows another actress's face (a good photo under the wrong name) is moved to the right actress instead of being thrown out, when the face match is strong.
- Photos that arrive outside a normal batch (r18.dev) are face-checked too, so duplicates and wrong-person photos no longer linger.; during a long photo fetch the face check also runs every ~2.5 minutes
- r18.dev is now a standard actor source: for every scraped movie, its actresses get their r18 id, Japanese name and (when missing) a photo; two names with the same r18 id are noted as the same woman.
- Face check also joins photos of the same actress saved under two spellings (e.g. Ruri Saijo and Saijou Ruri) under one name, only when the faces agree; the other name becomes an alias.
- Actor names that differ only in how a long vowel is written (Saijo / Saijou / Saijoh) now count as the same actress, so their photos sit in one group.
- Closing the scraper window with X (or Esc) now forgets the scrape. "Resume" only appears after you press Stop or Minimize, or if Kuraya crashed.
- A red "No" cross next to the Resume button (toolbar and floating button) drops the paused scrape for good.
- The scraper no longer reads its genre files (about 0.9 MB) while drawing, which could hold the mouse back for a few seconds; they load in the background when it opens.
- The scraper no longer loads the whole movie database from disk when it opens or checks 'already in library' - it uses the list already in memory (this was the multi-second stall).
- Actor photos are fetched while you scrape: the actors of the movie on screen go first, and their photos appear in the scraper within a minute or so.
- Video search "Add screenshot": works again, and pastes a screenshot from the clipboard (Win+Shift+S) first.
- Video search by screenshot now works with only a screenshot (it did nothing when the description box was empty), and it reads the on-screen text to build search terms.
- Video search by screenshot now searches the sites with the actress name plus an English title keyword (like "Tamaki Mai widow"), then widens if nothing is found - the way a Google search finds it.
- Fixed a total freeze (5+ minutes, "Not Responding") that could hit while scraping: when background actor photos finished, Kuraya re-read the whole actors folder once per actor. It now refreshes the photo list in the background and reads the folder at most once.
- The Kuraya icon and logo now have a pure black background, edge to edge, so no square edge shows on a black desktop or taskbar.
- Dark theme: the page background is now pure black, matching the logo; panels and the toolbar stay slightly lighter.
- The old "Dark" theme is removed; Picasa Dark (now black) is the dark theme and the default. Anyone who had "Dark" gets Picasa Dark.
- The "Professional" theme is removed as well; it also opens as Picasa Dark. Two themes are left: Picasa Dark and Picasa Light.
- Remote (tablet) playback: lighter picture filters so the tablet no longer drops frames, and the PC sends the video in smaller, steadier pieces in smooth mode. Needs the new remote app on the tablet.
- Refill Missing: for kinky movies (BDSM, femdom, bondage...) Rinryu is the first priority and its title, series, actors and genres are never overwritten; other sources only fill what Rinryu left empty. Also fixed a crash for movies whose stored actors/genres were saved in the longer form.
- Movies in the known Rinryu series (Doris, Livestock Candidate Club, Livestock Chair Way, Meat Toilet Way, Perverted Torture Princess, Project Zero (Next), Pure Gold, Tongue Doll Way, Tsumikisha, Yapoo's Market (Venus)) always get Rinryu first.
- Fixed the 3-minute freeze after Refill Missing: it started the old automatic genre sort over the whole library (and could move folders). That automatic step is now off; sorting only happens when you start it in Movie Sorter.
- Removed the old "Auto-Sort Movies" entry from the tray menu; it used the old sorter and could undo the new folder layout.
- Checked every other mover: right-click "Move to genre folder" now moves into the new layout (Maker, then genre folders) like the Movie Sorter; the old automatic fanart sorter can no longer move movies.
- Actor photos are now checked by FACE: duplicates, covers and photos of the wrong person are moved out (reversible) and the same check runs after every automatic photo fetch.
- Picasa Dark theme (the one most people use) is now black too: pages pure black, panels near-black, on every screen and dialog. The Kuraya logo shows in colour on black, empty parts of the page and fades out over covers and text.
- Actor photos that were the same picture for several different actresses are moved out of the cache (reversible); the scraper fetches proper ones.
- The scraper window used to read ~26,000 actor photo files in one go while drawing, so mouse and keyboard stalled 3–6 seconds. The photo list is now built in the background; the small round photos appear a moment later.
- The background subtitle-watcher PowerShell now closes when Kuraya exits (all other PowerShell helpers were already tracked).
- Kuraya froze for seconds while the video converter went through thousands of
- Movies you downloaded and then deleted on purpose now carry a red label
- Settings → Media → **Video compression**: choose *smallest* (480p), *balanced*
- Streaming to the Android remote stuttered: the PC blew a 540p movie up to
- The mouse froze for several seconds again and again while the subtitle
- Actress photos: the same picture could be saved under many actresses with
- The guide and the website now describe Edit Everything, series renaming,
- New logo: the original dancer with her whole body (hair, hands, feet and the
- The logo now shows faintly behind every page and every dialog, so Kuraya is
- Help → **About Kuraya**: version and date, which edition you have, the
- When a newer version is ready, the Help button shows a green dot and its menu
- The project page's comparison table is grouped and tidier, and no longer

## 2.0.3-beta.1 — 2026-10-13 — safer deleting, better actors, help on every button
- Right-clicking a movie that is not selected now acts on that movie only, like
- The delete question lists every movie, shows the count in big red letters and
- The scraper shows each actor as a card with ALL her photos; click one to make
- Male actors that only some sites list (they show the whole cast) are hidden,
- One entry per actress whatever the spelling ("Haruka Kitagawa" /
- Each actor card shows her bio (born, height, measurements, cup) and whether
- Photos and bios of a scraped cast are fetched in the background; the actor
- In a bulk scrape, names you type in stay with their own movie.
- Every button, switch and menu entry explains itself when you hover it.
- Less drive work at start-up.
- The scraper's Play button and photo boxes no longer overflow.
- The freeze detector also notices when the window stops reacting.
- **Edit Everything…** (right-click) is the one editor for title, genres
- The right-click menu is grouped (Play, Open Folder, Movie …), every entry
- Series Browser merges all sites, no "choose a source" step; the series name
- Scraper: picking the right movie from "Multiple Movies Found" works the
- Subtitles: speech-to-text really runs again (it was skipped and "finished"
- Actor photos: no more photos of a different actress with the same first
- Calmer start-up (less drive work), no more hangs while the Task Console runs
- Clicking the taskbar icon shows the running Kuraya instead of starting a
- Recent searches: newest on top, no half-typed entries.
- Duplicates-folder movies show with their fanart; the Android remote finds the
- Installing a new version removes the old program files first, and Kuraya
- The public edition contains nothing from the developer's own setup.
- Metadata Backfill now uses the same actor rule as the scraper: one entry per
- The actor list shows new photos as soon as the background photo search
- Right-clicking a movie that is not selected now selects ONLY that movie (hold
- After a right-click action on several movies finishes, they are deselected.
- The bulk delete question lists EVERY movie (not the first 5), shows the count
- The scraper's actor box grows with the number of actors instead of cutting
- Each actor card says whether the name was already in the movie's file or
- Movie Details and the actor list now find an actor's photos whatever the
- Scraping several movies at once: actor names you type in by hand now go to
- Genres and actors typed on the movie on screen are no longer lost when you
- The scraper shows each actor's bio under the photos (born, height,
- A newly scraped actress now shows up in the actor list about 10 seconds
- The "hidden" line names JavLibrary too.
- The freeze detector now also notices when the WINDOW stops reacting (mouse,
- The Play button no longer overflows: icon, PLAY VIDEO and the file name now
- The grey "no photo" box no longer overflows; it shows a short reason and the
- Male actors that JavLibrary lists (it shows the whole cast, not only
- The scraper shows each actor as a card with **all her photos**. Click a photo
- **Male actors are left out.** JAV-GURU, R18.dev, Warashi and JavLibrary list
- The same actor is now also saved only once, whatever the spelling (before,
- The Play button in the scraper is much smaller, so there is more room.
- Kuraya no longer walks through every folder on all your library drives a few
- The inbox subtitle check after starting only opens inbox folders that changed
- The scraper no longer lists the same actress several times when sites spell
- Scraping a movie now also fetches photos and bios for its actors in the
- The scraper shows a small photo before each actor name. Click it to see all
- A chosen main actor photo was forgotten after a restart.
- The last controls without a tooltip got one. Buttons that did nothing when
- Genre review → the **"Add to..." list** next to an unknown genre now works: the
- The "fill bios" switch in Media Tools explains in plain words what it does.
- **Every button, switch, tab, menu entry and dropdown now has a tooltip** that
- All tooltip texts are collected in one list, `docs/TOOLTIP_TEXTS.txt`, so a
- The subtitle watcher that starts with Kuraya now watches **your** library and
- The public download no longer contains the developer's own tools, folder names
- Media Tools → Metadata: with all sections open the page showed a yellow
- Actor photo scraper: a run that started from an old, left-over resume point
- The tooltip guard (`#1860`) now checks all of `lib/` (not just `lib/ui/`) and
- Right-click: **Edit Everything…** is the one editor (title, genres g1–g4,
- Changing genres or a series name for a movie in a series asks: only these
- The editor shows the current Series / Studio / Director, also when several
- Series Browser: no more "choose a source" — all sites are merged; a renamed
- Scraper: the series name you pick or edit is the one saved; the movie's own
- Subtitles: a website's uniform tag alone no longer blocks subtitles (184
- Tray icon library updated (hot restart no longer leaves a ghost icon).
- JavGuru download links work again (also the -MR uncensored posts), shown as
- Clicking the taskbar icon opened a new Kuraya each time instead of showing the
- The window froze for seconds when you came back to it.
- Actor photos: no more photos of a different actress with the same first name;
- Right-click → Edit ▸ → **Edit Genres g1–g4…** is back (it went missing when
- In the scraper, picking the right movie from "Multiple Movies Found" seemed
- Subtitles were "made" in a fraction of a second: the speech-to-text step
- The app now finds its own scripts next to Kuraya.exe as well, not only in
- Installing a new version first removes the old program files, so nothing
- With the Task Console on Auto, the app could hang for up to 13 seconds at a
- After a restart the drives worked hard for several minutes and the app felt
- Every entry in the right-click menu, including the group names, now shows
- The right-click menu on a movie is now grouped: Play, Open Folder, Movie
- "Flag for Review" is now called **Mismatch**, the same word as on the movie
- Removed from the menu: Edit Genres (Quick Edit does it), and items that did
- The Android remote no longer needs the PC's IP address typed in. When it

## 2.0.2-beta.1 — 2026-10-10 — duplicates show with the Fanart flag
- The Duplicates folder movies were added without their fanart/poster
- Choosing **Duplicates** as source showed nothing. The Duplicates folder is
- A keyword search could take almost 3 minutes: MissAV, JavTrailers and
- Movies whose code contains "UC" (JUC-, RBUC- …) were shown as an
- After the subtitle job finished scanning, the app froze for minutes while it
- The app no longer freezes while the Task Console shows "Scanning..." for
- The freeze watchdog now records every hang of 3 seconds or more (was 8), so
- New setting "Subtitle Edit program" (Settings > Paths > Tools): the
- The PC no longer freezes when the Android remote loads or refreshes its
- The Kuraya icon is zoomed in another 20 %.
- The Kuraya icon is now just the sun and the dancer, without the dark square,
- The Kuraya icon is zoomed in 25 % on the logo, so it looks bigger on the
- Kuraya now gives Windows its icon in the exact size your screen needs, big
- The Android remote has the Kuraya logo as its app icon, and a dark Kuraya
- The public remote hides New Releases (it is all about download links), and
- Kuraya now keeps a second copy of your settings in `%APPDATA%\Kuraya`.
- Setup -> browser extension: one button per browser you have ("Add to Edge",
- Setup -> JDownloader 2: "I have it - browse" to point at JDownloader2.exe
- The welcome guide on an empty library has a close button. "Show the welcome
- Movies that come from the Pre-Inbox now get their English subtitle in the
- The app no longer freezes for about half a minute when many Pre-Inbox movies
- Pre-Inbox no longer seems to run twice: "Item n of N" now counts only the
- Pre-Inbox → **Compare & decide** shows the covers (fanart + poster) of both copies again instead of "No images available"
- **Setup → Tools** explains the optional **browser extension for Edge/Chrome** (faster scraping of Cloudflare-protected sites) with step-by-step install and a button that opens its folder. Also on the website and the project page
- Browser extension 1.7.15 — talks to Kuraya on this PC only
- You can select and copy text again — actress names, DVD-IDs, titles — in **Movie Details**, the **Scraper** and the **Pre-Inbox** comparison
- The Kuraya icon fills its whole space, so the sun and the dancer look about a third bigger on the taskbar and in the Start menu

## 2.0.1-beta.17 — 2026-10-06 — no more freeze at start
- **Kuraya froze for up to two minutes after starting** with a big library. A cover-image warm-up that was meant to run in the background read every movie folder before the first screen. It now really runs in the background and the window responds straight away

## 2.0.1-beta.16 — 2026-10-06 — updates built in
- **Automatic updates:** Kuraya tells you when a new version is out and installs it with one click (Install now / Later / Skip this version). Also under **Help → Check for updates**. Your settings, folders and library are kept
- **Only one Kuraya at a time** on the same library cache — starting it again brings the open window to the front instead of risking damage to the database
- 21 software libraries updated to their latest safe versions, including two that their makers had withdrawn

## 2.0.1-beta.15 — 2026-10-06 — measuring the startup freeze
- Kuraya measures how long the first sort/filter of a big library takes and records it in the log, to find the cause of a freeze some users see right after starting

## 2.0.1-beta.14 — 2026-10-06 — Duplicates folder, correct explanation
- The **Duplicates folder** is for DVD-IDs that clash: two *different* movies with the same DVD-ID. "Keep both" moves both there so neither overwrites the other — now explained in Settings → Folders, on the website and on GitHub
- The welcome screen no longer flashes at every start while your library is still loading — you see "Loading your library…" instead

## 2.0.1-beta.13 — 2026-10-06 — subtitles must fit
- When a new copy replaces a movie you own, its old subtitle is only kept if it **fits**: same length = kept; only a different intro = every line is moved to match the new audio (lip-sync); anything else = the old one is switched off (.old) and a new subtitle is made from the new copy's own audio
- Pre-Inbox: a movie you already own now says **"WAITING FOR YOU"** with its own **Compare & decide** button, instead of an hourglass that looked frozen
- Pre-Inbox: after deciding, the movie's card disappears instead of staying as "waiting"

## 2.0.1-beta.12 — 2026-10-06 — subtitles: only what is missing
- Automatic transcription + translation works through **Favourites → Inbox → Library** and only takes movies **without** an English subtitle. An existing subtitle is never redone automatically (right-click still can). When nothing is missing, the graphics card is free for the other jobs
- Website explains what the **Duplicates folder** is for

## 2.0.1-beta.10 — 2026-10-06 — cleaner toolbar
- Toolbar: every button is a dark chip with a white icon, in every dark theme
- Toolbar: the left and right sides are balanced, so the search box is never cut off
- Setup always shows the folder page with **Browse**, also when you update — it used to skip it and install over the last folder

## 2.0.1-beta.9 — 2026-10-06 — Help and problem reports
- **Help** button (blue ?, top right): *What every button does*, *Troubleshooting* and **Report a problem** — Kuraya saves a log report on your Desktop and opens the problem page; just drag the file in. The report never contains passwords, API keys or settings
- **Troubleshooting** page with quick fixes for the most common problems: fetterbr61.github.io/Kuraya/troubleshooting.html
- Actor Photos said "With photo 0" although photos were there
- A "?" placeholder picture was saved as an actress photo

## 2.0.1-beta.8 — 2026-10-06 — actor photo sources shown
- The actor photo scraper shows which sources answered for each actress (Warashi, JavDatabase, DMM, SexTB) and counts all four at the end — before, only Warashi was listed although all four were used

## 2.0.1-beta.7 — 2026-10-06 — Actor Photos fix
- Media Tools → **Actor Photos** showed a grey screen on a new install (no actor photos yet)

## 2.0.1-beta.6 — 2026-10-06 — move folder content
- Changing a folder in Settings asks whether its **content should move along**. Same drive = instant; another drive = copy first, then Kuraya asks before removing the old copies. Nothing is ever overwritten, and you can stop it in the Task Console

## 2.0.1-beta.5 — 2026-10-06 — work folders ready
- The Subtitle queue, Hardsub extraction and Duplicates folders are created inside the Kuraya folder automatically when they are not set yet. Folders you chose yourself are never changed

## 2.0.1-beta.4 — 2026-10-06 — installer folder fix
- Setup no longer puts Kuraya in a doubled `...\Kuraya\Kuraya` folder left over from an old version — it suggests the right folder and brings your settings along
- Choosing your own library folder in Setup replaces Kuraya's empty starter folder, so you don't end up with two libraries

## 2.0.1-beta.3 — 2026-10-06 — version in the title
- The window title shows the version right after the name, e.g. "Kuraya 2.0.1 Beta 3"
- New help page on the website: **what every button does** — fetterbr61.github.io/Kuraya/buttons.html

## 2.0.1-beta.2 — 2026-10-06 — public version tidy-up
- Scat Japan, JAV Porn Club, Pornolab, Rinryu and Body Fluids are gone from the public version everywhere: scraping, **Scraper Calibration** and **Settings**
- **Local & LAN browser** works like the Android remote: only movies are shown (no torrents, subtitles or installers), plus Home, **All movies** (every movie in all subfolders) and **Not in app** (hide movies already in your library)

## 2.0.1-beta.1 — 2026-10-06 — Kuraya 2.0.1 Beta
- **Tube browser** is back in every version — browse, play and keep favourites; downloading stays switched off in the public version

## 0.9.0-beta.15 — 2026-10-06 — new logo position
- The Kuraya logo: the dancer now sits lower in front of the sun (program, Setup and tray icon)
- The logo is shown as a faint background behind the library

## 0.9.0-beta.14 — 2026-10-06 — Kuraya's own player everywhere
- **Play** in Movie Details, the duplicate compare and the multi-file window opened Windows' default player (VLC). They now use Kuraya's own player
- Series Browser showed a blank card for an owned movie whose cover was only on disk
- The "AI SUB" / "ENG SUB" badges are gone from the movie card — the T / E / D letters at the bottom already show it

## 0.9.0-beta.13 — 2026-10-06 — New Releases button
- **New Releases** has its own big button in the top toolbar (it was hidden in the View list). Press it again to go back to your library
- The big toolbar buttons are always **centred** in the window, whatever is on the left or right
- **Tidier filter and sort lists**:
- "Soft Eng Subs" actually listed movies with **burned-in** subtitles — the wrong-named option is gone

## 0.9.0-beta.12 — 2026-10-06 — English subtitles without a key
- **Free English subtitles.** Without a DeepSeek key, Kuraya now makes English straight from the movie audio with Whisper (the same as Subtitle Edit's "Translate to English"). Free and on your own PC; the English is rougher
- **DeepSeek key box** in Setup → Tools, plus a one-time popup explaining what the key is, what it costs (about 3 US cents per movie) and how to get one. Add a key and Kuraya makes better English and upgrades the free subtitles automatically
- **Beta testers wanted** section on the project page and in the release notes
- A translation that failed no longer shows as "finished — sub ready"

## 0.9.0-beta.11 — 2026-10-06 — clearer welcome screen
- The welcome screen now says when your folders are set but the library is still empty, and shows how many movies are **waiting in your Inbox** with a **Process Inbox** button right there
- Step 2 (helper tools) gets its green tick once FFmpeg is installed

## 0.9.0-beta.10 — 2026-10-06 — the Kuraya logo
- The **Kuraya logo** (dancer in front of the rising sun) is now the program icon — Kuraya.exe, the installer, the taskbar, the Start menu and the system tray
- Setup: choosing a folder with **Browse** installs into exactly that folder — no extra `Kuraya` subfolder added

## 0.9.0-beta.9 — 2026-10-06 — a real Windows installer
- **Kuraya-Setup.exe** — a normal Windows installer: Start-menu entry, optional desktop shortcut, uninstall from Windows Settings > Apps. No administrator rights needed
- **Updating = run the newer Setup**: it finds your installation and replaces only the program files — settings, folders, cache and tools stay
- The zip stays available as a portable alternative

## 0.9.0-beta.8 — 2026-10-06 — updates keep your settings
- The download now always unpacks into **one folder called `Kuraya`** — unzip a new version to the same place, answer **Replace**, and your settings, folders, cache and tools stay
- If a new version is unzipped somewhere else, it **takes over the previous install's settings** on its first start — no Setup, nothing to set again

## 0.9.0-beta.7 — 2026-10-06 — cleaner transcribe progress
- The Transcribe card in the Task Console no longer fills up with technical library warnings — it shows only the movie and its progress

## 0.9.0-beta.6 — 2026-10-06 — quieter start, simpler toolbar
- A new install starts with background tasks **Auto OFF** — nothing runs on its own until you switch Auto on in the Task Console

## 0.9.0-beta.5 — 2026-10-06 — cleaner cards and sort panel
- **One status row on the movie card**: `V F P N │ B T E D` at the bottom — Video, Fanart, Poster, NMP │ Burned-in, Transcript, English made by Kuraya, Downloaded English. The separate S/E/D boxes at the top are gone; hover a letter to see the files behind it
- **Sort panel in the scraping window tidied**: "type path" and "re-read" are small icons with tooltips, "confirm" (apply to the whole series) only shows when the movie has a series, and the four 🔗 g1–g4 chips are one compact chip
- The **auto-sort** switch moved from the scraping window to **Settings > Scraping** — it was a global setting, not about the movie on screen

## 0.9.0-beta.4 — 2026-10-06 — loading screen, Setup and a welcome guide
- The **Setup window now opens by itself** on a new install — it never did, because it was only triggered when movies were already in the database
- No more PowerShell / console windows popping up — Kuraya now has one hidden console that all its helper programs share
- The close dialog was in Danish — now English ("Quit? Do you want to close Kuraya?")
- The Task Console no longer pops up on its own when Auto is switched OFF — open it from the toolbar when you want it
- The window no longer stays white while Kuraya starts: a loading screen with a spinner shows what is happening
- The first start of a new install is much faster — the scraper health check (which test-scrapes several sites, about a minute) now runs in the background
- A new install **creates its own Library, Inbox and Pre-Inbox folders** inside the Kuraya folder, so it works at once; Setup explains you can change them any time in Settings > Paths
- The **CF Cookie Bridge** browser extension (Edge/Chrome) is now in the download, in the `Browser extension` folder — it makes scraping Cloudflare-protected sites fast
- **Welcome guide** on an empty library: the four steps to your first movies, with Open Setup and Scan library buttons

## 0.9.0-beta.3 — 2026-10-06 — no more fixed drive folders
- Removed every remaining folder fixed to the developer's drives: sorting fallback (one fixed drive → the movie's own drive), genre-sort base folders (→ your library folders), converter order, series-browser download folder (→ your Downloads, setting `downloadFolder`), folder-browser thumbnails (`C:\Temp` → `Cashe\video_thumbs`), ImageMagick (`H:\` → setting `imageMagickPath` or PATH), Desktop paths (→ your own home folder)
- A new test fails the build if a fixed drive folder ever returns to the code
- Setup's tool list (full version only) also lists JDownloader 2 and uTorrent

## 0.9.0-beta.2 — 2026-10-06 — fixes from the first test install
- A new install pointed its Pre-Inbox (and hardsub folder) at the developer's own `K:\` drive — a new install now starts with **no** folders set; they are chosen in Setup
- Default tool and folder paths lost their backslashes (`…DesktopTools`), so tools in `Desktop\Tools` were never found and the anime-whisper check looked in the wrong place — now tested with real values
- A new install spread its cache files (`objectbox`, `series_cache`, …) over the program folder instead of `Cashe\`
- The program is shipped as **Kuraya.exe** (was `new_media_player.exe`)
- Project file guard can no longer move `settings.json` or other files the app reads
- User guide: how to update and remove (there is no uninstaller — it is portable)
- GitHub repository tidied (root 179 → 25 files; no library lists) and a PayPal donate button added
- The source on GitHub now includes the build files (`CMakeLists.txt`) and app icons that the first upload missed

## 0.9.0-beta.1 — 2026-10-06 — first numbered version (TEST version)
- **Kuraya name, slogan and branding** — "Where Your Japanese Adult Movies Lives."
- **Public build** — download / torrent / link features hidden behind the public-build switch, with a preview button
- **Movie Details page**
- **R18.dev** as a metadata source and as a series source
- **First-start Setup** — choose folders, see which helper tools are missing, download portable tools into `Kuraya\Tools`; a feature that needs a missing tool now says so
- **Version number + changelog**
- **User guide** — HOW_KURAYA_WORKS.txt in the download and docs/how-kuraya-works.md
- g1 genre no longer takes the "receiver" word (Submissive-Woman, Amateur-Girls) as the one in control
- JavLibrary link lookups run one at a time, 4 s apart — a burst had triggered a Cloudflare ban
- No user-specific `C:\Users\...` paths left in the app or the scripts it runs
- Video Repair failed every swap with "file in use"
- Task Console overflowed at the bottom
- Hardsub-OCR banner showed program code
