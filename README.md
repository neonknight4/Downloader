# YouTube Downloader (MP3 / MP4 by round)

A small JavaFX desktop app I use to collect music and video clips for our pub quiz. You paste a list of links grouped by quiz round ("oblast"), and the app downloads each group into its own folder as MP3 or MP4.

- runs `yt-dlp` and `ffmpeg` as external processes (`ProcessBuilder`) and streams their output into a log window
- files are named `1`, `2`, `3`... from a chosen start index, because the quiz's VBA macros expect that order, or keep their original titles
- stop button, per-format cleanup of temporary files, a list of failed downloads at the end, copy of the whole log
- dark theme UI with a progress bar
- Windows installer built with `jpackage` and WiX (`build-windows.bat`, and the GitHub Actions workflow)

**Stack:** Java 17, JavaFX, Maven.

The UI text is in Serbian. Use it only for content you have the right to download.
