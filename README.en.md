<p align="center"><img src="banner.png" width="320" alt="Movie Revizor"></p>

<h1 align="center">Movie Revizor</h1>

<p align="center">
A movie and TV show catalog with a player for Android TV, Android and Windows
</p>

<p align="center">
<a href="https://github.com/web-revizor/movie-revizor-releases/releases/latest"><b>Download</b></a> ·
<a href="https://t.me/movie_revizor">Telegram channel</a> ·
<a href="https://t.me/movie_revizor_chat">Chat</a>
</p>

<p align="center"><a href="README.md">Українська</a> · <b>English</b></p>

The app contains no video: you add sources with plugins. There are no ads or analytics either.

## Screenshots

| Movie page | Player with subtitles |
|:---:|:---:|
| <img src="screenshots/en/movie.jpg" alt="Page of the movie Sintel on Android TV"> | <img src="screenshots/en/player.jpg" alt="Paused player: subtitles, time bar and buttons"> |
| **Choosing subtitles** | **Side menu** |
| <img src="screenshots/en/subtitles.jpg" alt="List of subtitles in the player"> | <img src="screenshots/en/menu.jpg" alt="Open side menu with movie and TV show collections"> |
| **Plugins from a repository** | **Plugin permissions** |
| <img src="screenshots/en/plugins.jpg" alt="Repository window with a switch for each plugin"> | <img src="screenshots/en/permissions.jpg" alt="Plugin permissions window with switches"> |
| **Torrent settings** | **Interface settings** |
| <img src="screenshots/en/torrent.jpg" alt="Torrent settings: memory, sharing, load before start"> | <img src="screenshots/en/interface.jpg" alt="Interface settings: animations, blur, background image"> |

<sub>The screenshots show the film "Sintel": © copyright Blender Foundation | [www.sintel.org](https://durian.blender.org/sharing/), licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). The app's interface is shown over the frames.</sub>

## Features

### Catalog

- The home screen has collections of popular, new and top rated titles, separate for movies and TV shows.
- Search by title, browse genres, or open the pages of actors and directors with their movies.
- A movie page has a description, rating, trailer, cast and similar movies.
- TV shows are split into seasons and episodes, and every episode has a description.
- The data comes from TMDB. You can choose the language of descriptions separately from the app language.
- You can hide movies by their original language.

### Watching

- The app remembers where you stopped: on pause, when you switch episodes and when you close the player.
- Episodes of a season play one after another, and Continue opens the next one you haven't watched.
- Cards show watched episodes and a progress bar; seasons show a count such as "watched 5 of 10".
- You can mark an episode or a whole season as watched, or remove the mark.
- A counter shows how many new episodes have come out since you last watched.
- There are favorites and a watch history.
- On Android TV, your history appears in the Continue watching row on the TV's home screen.

### Player

- The player is built in, and you can control all of it with the remote.
- You can choose the quality, subtitles and audio track. Subtitles in the app language turn on by themselves if there are any.
- On Android TV, the screen's refresh rate and mode switch to match the video. You can check this in Diagnostics.
- On Windows the player is the same. F or a double-click opens full screen, the mouse wheel and keys change the volume, and the arrow keys seek.
- The built-in file manager opens video files stored on the device.

### Torrents

- The video stays in memory, is never saved to disk and starts playing as soon as its beginning has loaded.
- If the torrent holds a TV show, you choose the voice-over, season and episode, and switch episodes without leaving the player.
- The player shows the buffer, the number of peers and the speed.
- In the settings you can change the amount of memory, how much loads ahead, encryption, the number of connections and public trackers.
- Sharing with other users is off by default. You can turn it on with a speed limit.

### Sync

- Sign in through Telegram, without a password: scan the QR code on the screen or use the button in Telegram.
- Favorites, history and watched episodes are the same on all your devices.
- The device list shows the app version and the time of the last sign-in. You can rename a device or sign it out remotely.
- The bot tells you when a new device signs in.
- You can delete your account together with all its data on the server.
- Without signing in, everything works on one device.

### Watching together

- Create a room to watch one video on several devices.
- Invite others with a link, a QR code or a short code.
- The host controls playback, and pausing and seeking stay in sync for everyone.
- If your video runs ahead of or behind the others, shift it by 5 seconds.

### Telegram Mini App

- Favorites, history and search are available in Telegram on your phone.
- From there you can also control the app on your devices and use the remote for a watch-together room.
- You can see the plugins on your devices too. Adding or enabling a plugin has to be confirmed on the device itself.

### Plugins

- You connect a plugin repository by its address and turn on each plugin separately.
- A plugin's window lists its permissions, and you can turn off any of them.
- Plugins update in the background. If a new version doesn't work, the previous one stays.
- The app tells you about updates and new plugins in the repositories you've connected.
- You can view and delete the data a plugin has saved.
- Want to write your own plugin? See the [documentation and examples](https://github.com/web-revizor/movie-revizor-plugin-ts) (in Ukrainian).

### Interface

- On Android TV, you can reach everything with the arrows and the OK button.
- Phones have their own interface, made for a touch screen.
- On Windows you use a mouse and keyboard.
- The background is a frame from the movie in focus. You can blur it, and you can turn animations off.
- The interface is available in Ukrainian and English.

## Devices

- **Works on:** Android TV and TV boxes, phones and tablets with Android 8.1 or later, Windows 10 and 11 (64-bit)
- **Doesn't work on:** iPhone, iPad, Apple TV, Samsung (Tizen) and LG (webOS) TVs

## Installation

Download the app only from the [Releases](https://github.com/web-revizor/movie-revizor-releases/releases/latest) page: copies on other sites may have been altered.

**Android TV.** There are two ways:
- copy `movie_revizor-v*.apk` to a USB drive and open it with a file manager on the TV;
- download the APK to your phone and send it to the TV with an app such as [Send Files to TV](https://sendfilestotv.app/).

The first time, Android will ask you to allow installation from this source.

**Android phone or tablet.** Download the APK and open it.

**Windows.** Download and run `MovieRevizorSetup-v*.exe`. The installer has no digital signature, so Windows may show "Windows protected your PC". If it does, click "More info" → "Run anyway".

After that, the app checks for new versions, shows the list of changes and installs updates itself.

## Limitations

Without plugins, only the catalog is available.

---

[Privacy policy](https://movie-revizor-auth.v-nikiforenko-96.workers.dev/privacy)

Movie and TV show data is provided by [TMDB](https://www.themoviedb.org/). This app uses the TMDB API but is not endorsed or certified by TMDB.
