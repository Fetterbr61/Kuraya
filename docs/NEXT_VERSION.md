# Coming in the next version of Kuraya

Changes made since the last public release (**2.0.6-beta.1**). They arrive with the next update; this page grows as the work goes on.

- When Kuraya was closed in an unusual way (its window killed, a crash, the power went off), the next start writes that in the log.
- When the graphics card can not read a video (some 10-bit, 4:2:2 or MJPEG files), the converter tries it once more with the processor reading it, and the log says why. Before, the file failed.
- The file and folder picker package is updated (file_picker 13.4.1). Nothing changes in how it looks or works.
- Packages updated: `file_picker` 13.3.3 → 13.4.1.
- Small updates of packages Kuraya is built with. Nothing changes in how it looks or works.
- Packages updated: `dbus` 0.8.0 → 0.8.1.
- New movies that Pre-Inbox moves to the Inbox are put on the Inbox scrape list at once. Before, they could wait up to 5 minutes while a helper program ran, and the log said a scrape was starting when none started. Nothing starts a scrape by itself; you still press Scrape.
- Kuraya is now built with Flutter 3.50.1. The tray icon package and its native helper are updated to the versions that work with it. Nothing should change in how it looks or works.
- Packages updated: `cnativeapi` 0.5.10 → 0.6.2, `nativeapi` 0.5.10 → 0.6.2, `nativeapi_flutter` 0.5.10 → 0.6.2, `tray_manager` 0.8.3 → 0.9.1.
- JavGuru gave every movie an empty cover: the site moved its images to a new server. The scraper, the cover pictures, New Releases and the remote now find covers on the new server again. Title, genres and actors were not affected.
- On the series cards in the scraper, a movie you already own now shows the fanart from its own folder. Before, it waited for a picture from the website and stayed empty when the site gave none.
- MissAV moved its pictures to a new server, so series cards, tag and genre searches, New Releases and covers from MissAV were empty. They find the pictures on the new server again.
- Pre-Inbox and scraping always go before background subtitles. Two holes let a background transcription start just after Pre-Inbox began, and Pre-Inbox then waited minutes for it. Background subtitle work now waits before every graphics-card job, and Pre-Inbox never waits for a background picture check.
- Two files like pg21a and pg21b are now seen as the two parts of one movie, also without a hyphen in the name. The automatic Pre-Inbox run keeps such parts in the Pre-Inbox, so you get the merge offer when you open it. Before, they went to the Inbox as two separate movies.
- The Android build files are updated to what the current Flutter needs (Gradle 9.5.0, Android Gradle Plugin 9.3.1, built-in Kotlin). Nothing changes for the Windows app.
- A page you opened yourself could land in the window the browser helper uses for websites, and the helper closed it within a minute. It now only closes pages it opened itself. Reload the helper in the browser's extension page to get the fix.
- A movie named by its title (for example Asian_femdom_Queens_Real_Live_2) was not found on Japan Femdom, although the site has it as 'vol. 2'. The scraper now compares only letters and numbers and ignores 'vol'.
- The scraper no longer says a movie is 'available on JavHard.net' when that site only repeated the search words.
- Everything Kuraya opens on the web now goes to Edge, where its browser helper lives: help pages, movie pages, search pages and the helper itself. Your default browser is left for your own browsing. Folders, video files and magnet links open as before.
- Japan Femdom now finds movies whose page address does not hold the movie code, by the file name written on the page (for example JGW-4873 and JP_old8). A code with a hyphen is searched with a space, because the site's search read the hyphen as 'not'. A code that only says 'volume 46' is never matched to another series' volume 46.
- Warashi has been down for weeks. Kuraya now checks it once a day (every 6 hours while it is down) and skips it everywhere while it does not answer, instead of trying it for every actress and movie. It is used again by itself as soon as it answers.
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
- Packages updated: `cnativeapi` 0.5.10 → 0.6.2, `nativeapi` 0.5.10 → 0.6.2, `nativeapi_flutter` 0.5.10 → 0.6.2, `tray_manager` 0.8.3 → 0.9.1.
- New movies that Pre-Inbox moves to the Inbox are put on the Inbox scrape list at once. Before, they could wait up to 5 minutes while a helper program ran, and the log said a scrape was starting when none started. Nothing starts a scrape by itself; you still press Scrape.
- Small updates of packages Kuraya is built with. Nothing changes in how it looks or works.
- Packages updated: `dbus` 0.8.0 → 0.8.1.
- The file and folder picker package is updated (file_picker 13.4.1). Nothing changes in how it looks or works.
- Packages updated: `file_picker` 13.3.3 → 13.4.1.
- When the graphics card can not read a video (some 10-bit, 4:2:2 or MJPEG files), the converter tries it once more with the processor reading it, and the log says why. Before, the file failed.
- When Kuraya was closed in an unusual way (its window killed, a crash, the power went off), the next start writes that in the log.

_Some changes are not listed here until they are released._
