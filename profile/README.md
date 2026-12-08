# 🎮 Beat Saber – Latest Modpack

A collection of Beat Saber mods, plugins, and libraries maintained and updated for the **latest version of Beat Saber**.

The goal of this organization is to make it easier to get a fully functional modded Beat Saber setup without having to manually search for, download, and update individual plugins and their dependencies.

## 📦 Download

**Get the complete modpack here:**

[⬇️ Download Latest Modpack (.zip)](404)

The ZIP archive includes all currently supported plugins and their required dependencies, ready to be installed.

## 📚 Included Plugins

The following plugins and libraries are currently included in the modpack. Names link to the fork in this organization, or to the original project when no fork exists.

### ⚙️ Core Libraries

Shared libraries that many other mods depend on.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|
| [BSIPA](https://github.com/BeatSaber-Latest-Modpack/BeatSaber-IPA-Reloaded) | The mod loader that injects all other plugins into the game. |
| [BeatSaberMarkupLanguage (BSML)](https://github.com/BeatSaber-Latest-Modpack/BeatSaberMarkupLanguage) | XML-based UI framework used by most mods for their menus and settings. |
| [SiraUtil](https://github.com/BeatSaber-Latest-Modpack/SiraUtil) | Utility and dependency-injection toolkit that gives modders more tools to extend the game. |
| [BS_Utils](https://github.com/BeatSaber-Latest-Modpack/Beat-Saber-Utils) | Basic shared utilities and game events for mods. |
| [SongCore](https://github.com/BeatSaber-Latest-Modpack/SongCore) | Loads custom songs and handles map requirements, suggestions and extra song data. |
| [SongDetailsCache](https://github.com/kinsi55/BeatSaber_SongDetails) | Fast offline cache of BeatSaver and ScoreSaber data for every song. |
| [LeaderboardCore](https://github.com/BeatSaber-Latest-Modpack/LeaderboardCore) | Lets custom leaderboards attach to the in-game leaderboard panel. |
| [CameraUtils](https://github.com/BeatSaber-Latest-Modpack/CameraUtils) | Standardizes object layers and rendering control for camera and visual mods. |
| [AssetBundleLoadingTools](https://github.com/BeatSaber-Latest-Modpack/AssetBundleLoadingTools) | Safely loads asset bundles and fixes legacy shaders in custom assets. |
| [AssetComponents](https://github.com/BeatSaber-Latest-Modpack/AssetComponents) | Components used by custom assets (notes, sabers, etc.) and their mods. |
| [Reactive Suite](https://github.com/BeatSaber-Latest-Modpack/reactive-mono) | Reactive UI libraries and SDKs used by newer mods such as BeatLeader. |
| [BeatSaberPlaylistsLib](https://github.com/BeatSaber-Latest-Modpack/BeatSaberPlaylistsLib) | Reads, writes and manages playlists for other mods. |
| [SabersCore](https://github.com/BeatSaber-Latest-Modpack/SabersCore) | Shared utilities for custom saber mods. |
| [ModifiersCore](https://github.com/BeatSaber-Latest-Modpack/modifiers-core) | Framework for creating and managing custom gameplay modifiers. |
| [ChatPlexSDK](https://github.com/BeatSaber-Latest-Modpack/ChatPlexSDK_BS) | Shared SDK required by the BeatSaberPlus modules. |
| [CatCore](https://github.com/BeatSaber-Latest-Modpack/CatCore) | Shared Twitch chat connection used by stream mods like EnhancedStreamChat and Cherry. |

### 📦 Third-Party Libraries

General .NET and web API libraries bundled because mods need them.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|
| [IniParser](https://github.com/rickyah/ini-parser) | Reads and writes INI configuration files. |
| [protobuf-net](https://github.com/protobuf-net/protobuf-net) | Fast Protocol Buffers serialization (used by SongDetailsCache). |
| System.IO.Compression | .NET library for compressing and decompressing streams. |
| System.IO.Compression.FileSystem | .NET library for working with ZIP files on disk. |
| [BeatSaverSharp](https://github.com/lolPants/BeatSaverSharp) | C# client for the BeatSaver API. |
| ScoreSaberSharp | C# client for the ScoreSaber API. |
| [websocket-sharp](https://github.com/sta/websocket-sharp) | C# WebSocket client and server library (used by PPPredictor). |
| [Yoga](https://github.com/reactive-platform/yoga-binding) | Layout engine used by the Reactive UI libraries. |

### 🗺️ Custom Map Support

Frameworks that let mappers go beyond the base game. They only activate on maps that require them.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|
| [Heck](https://github.com/BeatSaber-Latest-Modpack/Heck) | Core of the Heck suite: track animation and map-recommended settings. |
| [NoodleExtensions](https://github.com/BeatSaber-Latest-Modpack/Heck) | Precise control over note and wall position, movement and animation. |
| [CustomJSONData](https://github.com/BeatSaber-Latest-Modpack/CustomJSONData) | Allows arbitrary custom data in map files, required by the Heck suite. |
| [Chroma](https://github.com/BeatSaber-Latest-Modpack/Heck) | Colors notes, walls, bombs and lights, and lets maps restyle environments. |
| [LookupID](https://github.com/BeatSaber-Latest-Modpack/Heck) | Small native helper used by the Heck suite for fast ID lookups. |
| [MappingExtensions](https://github.com/Kylemc1413/MappingExtensions) | Older mapping framework for off-grid notes, precise walls and more. |

### 🎮 Gameplay

Mods that change or improve how the game plays.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|
| [ClearMind](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_ClearMind) | Hides non-gameplay V3 walls or makes walls transparent. |
| [IntroSkip](https://github.com/BeatSaber-Latest-Modpack/Intro-Skip) | Skips long empty intros and outros in songs. |
| [JDFixer](https://github.com/BeatSaber-Latest-Modpack/JDFixer) | Forces your preferred jump distance or reaction time across all maps. |
| [FocusMod](https://github.com/BeatSaber-Latest-Modpack/CS_BeatSaber_FocusMod) | Hides your score (or the whole HUD) except during breaks, so you can focus on the notes. |
| [NoteCutGuide](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_NoteCutGuide) | Adds a guide line to arrow notes showing the cut direction. |
| [MorePreciseNoteJumpDuration](https://github.com/BeatSaber-Latest-Modpack/MorePreciseNoteJumpDuration) | Lets you set the fixed note jump duration (reaction time) more precisely. |

> 💡 **Overlap:** Tweaks55 also has a "Make Walls Transparent" option. If that is all you need from ClearMind, use only one of them.

### 🕹️ Comfort & Controls

Mods for adjusting your setup, controllers and play space.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|
| [EasyOffset](https://github.com/BeatSaber-Latest-Modpack/EasyOffset) | Easy and precise controller offset (saber position and rotation) adjustment. |
| [Height](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_Height) | Set an exact player height and finer room offset and rotation steps. |
| [SmoothedController](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_SmoothedController) | Smooths controller movement in menus so the UI is easier to use. |
| [PauseKey](https://github.com/BeatSaber-Latest-Modpack/PauseKey) | Lets you set a custom key to pause the game. |
| [StepBackWall](https://github.com/BeatSaber-Latest-Modpack/StepBackWall) | Brings back the "Step Back" wall that warns you when you leave the play area. |

### 🎵 Songs & Playlists

Find, download, organize and rate custom songs.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|
| [BetterSongList](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_BetterSongList) | Adds filters, sorting and a saved state to the base-game song list. |
| [BetterSongSearch](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_BetterSongSearch) | Search and download songs in-game with many filtering and sorting options. |
| [BeatSaverDownloader](https://github.com/BeatSaber-Latest-Modpack/BeatSaverDownloader) | Browse and download songs from BeatSaver in-game. |
| [BeatSaverUpdater](https://github.com/BeatSaber-Latest-Modpack/BeatSaverUpdater) | Alerts you when a map has an update and installs the latest version. |
| [BeatSaverVoting](https://github.com/BeatSaber-Latest-Modpack/BeatSaverVoting) | Upvote or downvote songs on BeatSaver from in-game. |
| [PlaylistManager](https://github.com/BeatSaber-Latest-Modpack/PlaylistManager) | Loads, creates and organizes playlists in-game. |
| [LevelListExtension](https://github.com/BeatSaber-Latest-Modpack/levelListExtension) | Shows your high score and other map info directly in the song list. |
| [CustomCampaigns](https://github.com/BeatSaber-Latest-Modpack/BeatSaberCustomCampaigns) | Play user-made campaigns. |
| [DiTails](https://github.com/BeatSaber-Latest-Modpack/DiTails) | Shows extra map details (large cover, hash, BeatSaver description) and lets you vote from the menu. |

> 💡 **Pick one:** BeatSaverDownloader and BetterSongSearch both let you search and download BeatSaver songs in-game.

### 📊 Counters & Stats

Track your performance during and after a play.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|
| [Counters+](https://github.com/BeatSaber-Latest-Modpack/CountersPlus) | Configurable collection of in-game counters (accuracy, misses, notes, progress, etc). |
| [FCPercentage](https://github.com/BeatSaber-Latest-Modpack/FC-Percentage) | Shows your accuracy as if you had a full combo. |
| [PBOT](https://github.com/BeatSaber-Latest-Modpack/PBOT) | Shows your personal best accuracy at the same point in the song, so you can compare live. |
| [PPCounter](https://github.com/BeatSaber-Latest-Modpack/PPCounter) | Counters+ counter showing how much pp your current play is worth on ranked maps. |
| [BeatmapScanner](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_BeatmapScanner) | Analyzes a map's difficulty (star, pass and tech ratings, EBPM and more). |
| [SkillProgression](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_SkillProgression) | Shows where you stand by play style and suggests what to play next to improve. |
| [ExpCounter](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_ExpCounter) | Counters+ counter showing how much BeatLeader XP your current play is worth. |
| [FPS-Counter](https://github.com/BeatSaber-Latest-Modpack/FPS-Counter) | Shows your in-game FPS, with optional Counters+ integration. |
| [SliceVisualizer](https://github.com/BeatSaber-Latest-Modpack/BeatSaber-SliceVisualizer) | Shows how far off-center each cut is, to help you train accuracy. |
| [PPPredictor](https://github.com/BeatSaber-Latest-Modpack/PPPredictor) ([Core](https://github.com/BeatSaber-Latest-Modpack/PPPredictor.Core)) | Shows how much pp and rank a play could earn on ScoreSaber, BeatLeader and other leaderboards. |

### 🎥 Streaming & Recording

Tools for streamers and video creators.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|
| [Camera2](https://github.com/BeatSaber-Latest-Modpack/CS_BeatSaber_Camera2) | Advanced desktop cameras with multiple angles, layouts and much more. |
| [BeatmapInformation](https://github.com/BeatSaber-Latest-Modpack/BeatmapInformation) | Displays the current song's info behind the play space or as an overlay. |
| [HSVLayer](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_HSVLayer) | Changes the display layer of cut scores so they stay visible with UI hidden. |
| [ImBlindedByTheLights](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_ImBlindedByTheLights) | Static lights only in VR or only on desktop. |
| [EnhancedStreamChat](https://github.com/BeatSaber-Latest-Modpack/EnhancedStreamChat-v3) | Shows your Twitch chat in-game, in menus and during play, with emotes and emoji. |
| [Cherry](https://github.com/BeatSaber-Latest-Modpack/Cherry) | Lightweight Twitch chat song request system. |
| [wipbot](https://github.com/BeatSaber-Latest-Modpack/wipbot) | Adds a !wip chat command so viewers can send you work-in-progress maps to play. |
| [HttpSiraStatus](https://github.com/BeatSaber-Latest-Modpack/HttpSiraStatus) | Publishes live game state over HTTP and WebSocket for stream overlays and external tools. |
| [HttpStatusExtention](https://github.com/BeatSaber-Latest-Modpack/HttpStatusExtention) | Adds ranked map info and live ScoreSaber, BeatLeader and AccSaber pp/AP to HttpSiraStatus. |
| [HttpPlayButtonStatus](https://github.com/BeatSaber-Latest-Modpack/HttpPlayButtonStatus) | Sends a play-button event through HttpSiraStatus, for OBS scene-control scripts. |

> 💡 **Overlap:** BeatSaberPlus has its own Chat and Chat Request modules. Use EnhancedStreamChat and Cherry or the BeatSaberPlus modules, not both.

### 🎨 Cosmetics

Change how the game looks.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|
| [CustomNotes](https://github.com/BeatSaber-Latest-Modpack/BeatSaberCustomNotes) | Replaces the default notes with custom models. |
| [CustomSabersLite](https://github.com/BeatSaber-Latest-Modpack/CustomSabersLite) | Replaces the default sabers with custom sabers. |
| [HitScoreVisualizer](https://github.com/BeatSaber-Latest-Modpack/HitScoreVisualizer) | Colors and customizes the score popups when you hit notes. |
| [HideTheGradient](https://github.com/BeatSaber-Latest-Modpack/HideTheGradient) | Removes the gradient background added to older environments. |
| [KeepMyOverridesPls](https://github.com/BeatSaber-Latest-Modpack/KeepMyOverridesPls) | Stops the game from disabling your environment and color scheme overrides. |
| [CustomBanners](https://github.com/BeatSaber-Latest-Modpack/CustomBanners) | Replaces the main menu banners with your own images. |
| [PitchBlack](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_PitchBlack) | Turns off environment lighting events and effects for a dark, static environment. |
| [Nya](https://github.com/BeatSaber-Latest-Modpack/Nya) | Shows cute anime images from various web APIs in-game. |
| [CustomMenuMusic](https://github.com/BeatSaber-Latest-Modpack/CustomMenuMusic) | Plays your own .ogg songs as menu music, with a "Now Playing" display. |

> 💡 **Overlap:** BeatSaberPlus also has a Menu Music module. Use only one of them.

### 🏆 Leaderboards

Integrations with external leaderboard services.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|
| [ScoreSaber](https://github.com/BeatSaber-Latest-Modpack/pc-mod) | Official ScoreSaber leaderboard and ranked pp system. |
| [BeatLeader](https://github.com/BeatSaber-Latest-Modpack/beatleader-mod) | BeatLeader leaderboard with replays and ranked maps. |
| [AccSaber](https://github.com/BeatSaber-Latest-Modpack/accsaber-reloaded-plugin) | Leaderboards for AccSaber Reloaded, focused on accuracy maps. |
| [Hitbloq](https://github.com/BeatSaber-Latest-Modpack/Hitbloq) | Leaderboards for community-made map pools. |

### 🛠️ Utilities & Performance

Quality-of-life, tweaks and performance improvements.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|
| [BeatSaberPlus Suite](https://github.com/BeatSaber-Latest-Modpack/BeatSaberPlus) | All-in-one suite: stream chat, emote rain, chat requests, menu music, Multiplayer+ and more. |
| [GottaGoFast](https://github.com/BeatSaber-Latest-Modpack/CS_BeatSaber_GottaGoFast) | Greatly cuts load times when starting, restarting and leaving songs. |
| [Tweaks55](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_Tweaks55) | Collection of small tweaks (bomb color, disable debris, particles, and more). |
| [Enhancements](https://github.com/BeatSaber-Latest-Modpack/Enhancements) | Adds an in-game clock, reminders, break timer and separate volume controls. |
| [Scribble](https://github.com/BeatSaber-Latest-Modpack/Scribble) | Lets you draw in 3D in the game scene. |
| [TakeMeToResults](https://github.com/BeatSaber-Latest-Modpack/TakeMeToResults) | Adds a button that skips straight to the results screen. |
| [ModsTabSorter](https://github.com/BeatSaber-Latest-Modpack/ModsTabSorter) | Lets you reorder the entries in the MODS tab of the song selection menu. |
| MaybeStutterFix | Stops the audio sync from hard-snapping song time on small drifts, which can cause stutters. |
| MemoryMinimizer | Downscales custom song covers to save memory, and can let garbage collection run while paused. |

## 🔄 Updates & Compatibility

- Plugins are maintained with the goal of supporting the latest Beat Saber release.
- Dependencies are included whenever required.
- Outdated or incompatible plugins may be updated, replaced, or temporarily removed.
- Plugin availability depends on compatibility with the current game version.

## 📥 Installation

1. Download the latest modpack ZIP from the download link above.
2. Extract the archive.
3. Install the included files into your Beat Saber installation, following the included folder structure.
4. Launch Beat Saber and verify that the plugins load correctly.

Always keep a backup of your existing `Plugins`, `Libs`, and `UserData` folders before installing or updating.

## 💬 Feedback & Requests

Have a feature idea, found a bug, or want a plugin added? Contact **Loloppe** on Discord.

## ⚠️ Disclaimer

This organization is an unofficial, community-maintained collection of Beat Saber mods and libraries.

All plugins remain the property of their respective authors. Credit goes to the original developers and contributors.

This project is not affiliated with, endorsed by, or associated with Beat Games or Meta.

Please support the original mod developers whenever possible.
