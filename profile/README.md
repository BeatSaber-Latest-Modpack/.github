# Beat Saber – Latest Modpack

A collection of Beat Saber mods, plugins, and libraries maintained and updated for the **latest version of Beat Saber**.

The goal of this organization is to make it easier to get a fully functional modded Beat Saber setup without having to manually search for, download, and update individual plugins and their dependencies.

## Download

**Game version: Beat Saber 1.46.0 - 1.47.0.** This modpack is built for Beat Saber 1.46.0 - 1.47.0 only.

### Installer (coming soon)

A standalone installer is in development at [BeatSaber-Latest-Modpack/Installer](https://github.com/BeatSaber-Latest-Modpack/Installer). It is not released yet. Once available, it will:

- Find your Beat Saber folder automatically
- Let you pick which plugins to install, and bring in their dependencies
- Warn you when two selected plugins overlap or conflict
- Install the official BeatMods version of plugins that are verified to work with the modpack, and the modpack version of all others. You can pick the other version of a plugin yourself (with a warning for BeatMods versions that aren't verified, since they might not be compatible with the modpack plugins)

It runs on Windows. Linux (Proton) support works but has not been tested in-game yet.

Always keep a backup of your existing `Plugins`, `Libs`, and `UserData` folders before installing or updating.

## Included Plugins

The following plugins and libraries are currently included in the modpack. Names link to the fork in this organization, or to the original project when no fork exists.

### Core Libraries

Shared libraries that many other mods depend on.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | License&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|:---|
| [AssetBundleLoadingTools](https://github.com/BeatSaber-Latest-Modpack/AssetBundleLoadingTools) | MIT | Safely loads asset bundles and fixes legacy shaders in custom assets. |
| [AssetComponents](https://github.com/qqrz997/AssetComponents) | No license | Components used by custom assets (notes, sabers, etc.) and their mods. |
| [BeatSaberMarkupLanguage (BSML)](https://github.com/BeatSaber-Latest-Modpack/BeatSaberMarkupLanguage) | MIT | XML-based UI framework used by most mods for their menus and settings. |
| [BeatSaberPlaylistsLib](https://github.com/BeatSaber-Latest-Modpack/BeatSaberPlaylistsLib) | MIT | Reads, writes and manages playlists for other mods. |
| [BS_Utils](https://github.com/BeatSaber-Latest-Modpack/Beat-Saber-Utils) | MIT | Basic shared utilities and game events for mods. |
| [BSIPA](https://github.com/BeatSaber-Latest-Modpack/BeatSaber-IPA-Reloaded) | MIT | The mod loader that injects all other plugins into the game. |
| [CameraUtils](https://github.com/Reezonate/CameraUtils) | No license | Standardizes object layers and rendering control for camera and visual mods. |
| [CatCore](https://github.com/BeatSaber-Latest-Modpack/CatCore) | GPL-3.0 | Shared Twitch chat connection used by stream mods like EnhancedStreamChat and Cherry. |
| [ChatPlexSDK](https://github.com/BeatSaber-Latest-Modpack/ChatPlexSDK_BS) ([Core](https://github.com/BeatSaber-Latest-Modpack/ChatPlexSDK)) | MIT | Shared SDK required by the BeatSaberPlus modules. |
| [LeaderboardCore](https://github.com/BeatSaber-Latest-Modpack/LeaderboardCore) | GPL-3.0 | Lets custom leaderboards attach to the in-game leaderboard panel. |
| [ModifiersCore](https://github.com/BeatSaber-Latest-Modpack/modifiers-core) | No license | Framework for creating and managing custom gameplay modifiers. |
| [QuickOutline](https://github.com/BeatSaber-Latest-Modpack/QuickOutline) | MIT | Unity outline effect used by HighlightBombs (built into its DLL). |
| [Reactive Suite](https://github.com/BeatSaber-Latest-Modpack/reactive-mono) | MIT | Reactive UI libraries and SDKs used by newer mods such as BeatLeader. |
| [SabersCore](https://github.com/BeatSaber-Latest-Modpack/SabersCore) | MIT | Shared utilities for custom saber mods. |
| [SiraUtil](https://github.com/BeatSaber-Latest-Modpack/SiraUtil) | MIT | Utility and dependency-injection toolkit that gives modders more tools to extend the game. |
| [SongCore](https://github.com/BeatSaber-Latest-Modpack/SongCore) | MIT | Loads custom songs and handles map requirements, suggestions and extra song data. |
| [SongDetailsCache](https://github.com/kinsi55/BeatSaber_SongDetails) | MIT | Fast offline cache of BeatSaver and ScoreSaber data for every song. |

### Third-Party Libraries

General .NET and web API libraries bundled because mods need them.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | License&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|:---|
| [BeatSaverSharp](https://github.com/Auros/BeatSaverSharper) | MIT | C# client for the BeatSaver API. |
| [DynamicBone](https://assetstore.unity.com/packages/tools/animation/dynamic-bone-16743) | - | Bone physics (hair, cloth, tails) used by Custom Avatars. |
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) | GPL-3.0 | Video converter used by BeatSaberTheater to download videos. |
| [FinalIK](https://assetstore.unity.com/packages/tools/animation/final-ik-14290) | - | Inverse kinematics used by Custom Avatars to pose the body from your controllers and trackers. |
| [IniParser](https://github.com/rickyah/ini-parser) | MIT | Reads and writes INI configuration files. |
| [OpenVR](https://github.com/nicoco007/BeatSaber-OpenVR-API) | GPL-3.0 | SteamVR API bindings used by AlternativePlay for trackers. |
| [protobuf-net](https://github.com/protobuf-net/protobuf-net) | Apache-2.0 | Fast Protocol Buffers serialization (used by SongDetailsCache). |
| [ScoreSaberSharp](https://scoresaber.com) | - | C# client for the ScoreSaber API. |
| [System.IO.Compression](https://dot.net/) | - | .NET library for compressing and decompressing streams. |
| [System.IO.Compression.FileSystem](https://dot.net/) | - | .NET library for working with ZIP files on disk. |
| [Unity.XR.Hands](https://github.com/nicoco007/BeatSaber-UnityPackages/tree/main/Unity.XR.Hands) | GPL-3.0 | Unity hand tracking package used by Custom Avatars. |
| [websocket-sharp](https://github.com/sta/websocket-sharp) | MIT | C# WebSocket client and server library (used by PPPredictor and BSDataPuller). |
| [Yoga](https://github.com/reactive-platform/yoga-binding) | No license | Layout engine used by the Reactive UI libraries. |

### Custom Map Support

Frameworks that let mappers go beyond the base game. They only activate on maps that require them.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | License&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|:---|
| [Chroma](https://github.com/Aeroluna/Heck) | MIT | Colors notes, walls, bombs and lights, and lets maps restyle environments. |
| [CustomJSONData](https://github.com/Aeroluna/CustomJSONData) | MIT | Allows arbitrary custom data in map files, required by the Heck suite. |
| [Heck](https://github.com/Aeroluna/Heck) | MIT | Core of the Heck suite: track animation and map-recommended settings. |
| [LookupID](https://github.com/Aeroluna/Heck) | MIT | Small native helper used by the Heck suite for fast ID lookups. |
| [MappingExtensions](https://github.com/Kylemc1413/MappingExtensions) | MIT | Older mapping framework for off-grid notes, precise walls and more. |
| [NoodleExtensions](https://github.com/Aeroluna/Heck) | MIT | Precise control over note and wall position, movement and animation. |

### Gameplay

Mods that change or improve how the game plays.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | License&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|:---|
| [AlternativePlay](https://github.com/BeatSaber-Latest-Modpack/AlternativePlay) | GPL-3.0 | New play styles (Darth Maul, Beat Spear, Nunchaku, Flail) and modifiers such as One Color, No Arrows and No Sliders. |
| [Claws](https://github.com/BeatSaber-Latest-Modpack/BeatSaber-Claws) | MIT | Hard modifier that shrinks your sabers to 0.3 m and changes the grip. |
| [ClearMind](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_ClearMind) | MIT | Hides non-gameplay V3 walls or makes walls transparent. |
| [FailButton](https://github.com/qe201020335/FailButton) | MIT | Adds a button to the pause menu that fails the level. |
| [FocusMod](https://github.com/BeatSaber-Latest-Modpack/CS_BeatSaber_FocusMod) | MIT | Hides your score (or the whole HUD) except during breaks, so you can focus on the notes. |
| [HighlightBombs](https://github.com/BeatSaber-Latest-Modpack/HighlightBombs) | GPL-3.0 | Adds an outline to bombs so they stand out in dark environments (uses QuickOutline). |
| [IntroSkip](https://github.com/BeatSaber-Latest-Modpack/Intro-Skip) | MIT | Skips long empty intros and outros in songs. |
| [JDFixer](https://github.com/BeatSaber-Latest-Modpack/JDFixer) | AGPL-3.0 | Forces your preferred jump distance or reaction time across all maps. |
| [MorePreciseNoteJumpDuration](https://github.com/BeatSaber-Latest-Modpack/MorePreciseNoteJumpDuration) | MIT | Lets you set the fixed note jump duration (reaction time) more precisely. |
| [NoteCutGuide](https://github.com/Loloppe/BeatSaber_NoteCutGuide) | MIT | Adds a guide line to arrow notes showing the cut direction. |
| [NoteMode](https://github.com/BeatSaber-Latest-Modpack/NoteMode) | MIT | Note modifiers: remove one color, one color, no arrows, all chains or arcs, and the old bomb behavior. |
| [PracticePlugin](https://github.com/BeatSaber-Latest-Modpack/PracticePlugin) | MIT | Practice Mode speed control (10% to 500%), seek bar and section looping. |
| [SquatToBegin](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_SquatToBegin) | MIT | Makes you do a set number of squats before a level starts or resumes. |
| [TrickSaber](https://github.com/BeatSaber-Latest-Modpack/TrickSaber) | MIT | Spin and throw your sabers with configurable controller buttons. |

> **Overlap:** Tweaks55 also has a "Make Walls Transparent" option. If that is all you need from ClearMind, use only one of them.
>
> **Overlap:** AlternativePlay and NoteMode both have One Color and No Arrows modifiers. Turn each one on in only one of them. NoteMode's Remove Red and Remove Blue were made to go with AlternativePlay's play styles.

### Comfort & Controls

Mods for adjusting your setup, controllers and play space.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | License&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|:---|
| [BetterPause](https://github.com/BeatSaber-Latest-Modpack/BetterPause) | MIT | Customizable pause menu: colors, mapper name, button styles and more. |
| [DrinkWater](https://github.com/BeatSaber-Latest-Modpack/DrinkWater) | No license | Reminds you to drink water during play sessions. |
| [EasyOffset](https://github.com/BeatSaber-Latest-Modpack/EasyOffset) | MIT | Easy and precise controller offset (saber position and rotation) adjustment. |
| [FasterScroll](https://github.com/BeatSaber-Latest-Modpack/FasterScroll) | MIT | Faster song list scrolling with a custom acceleration curve and rumble. |
| [HapticsTweaker](https://github.com/BeatSaber-Latest-Modpack/HapticsTweaker) | MIT | Fine control over controller vibration for cuts, walls, saber clashes and more. |
| [Height](https://github.com/Loloppe/BeatSaber_Height) | MIT | Set an exact player height and finer room offset and rotation steps. |
| [IForgor](https://github.com/BeatSaber-Latest-Modpack/IForgor) | MIT | Shows the last notes and your saber angles in the pause menu, so you know how to resume. |
| [SmallMenu](https://github.com/BeatSaber-Latest-Modpack/BeatSaberSmallMenu) | GPL-3.0 | Makes the main menu smaller again. |
| [SmoothedController](https://github.com/kinsi55/BeatSaber_SmoothedController) | MIT | Smooths controller movement in menus so the UI is easier to use. |
| [StepBackWall](https://github.com/BeatSaber-Latest-Modpack/StepBackWall) | MIT | Brings back the "Step Back" wall that warns you when you leave the play area. |
| [WaitHoldUp](https://github.com/BeatSaber-Latest-Modpack/WaitHoldUp) | MIT | Opens the pause menu as soon as a map loads, so you start when you are ready. |

> **Overlap:** Tweaks55 has a song list scroll speed option and custom rumble. Leave them at their defaults if you use FasterScroll or HapticsTweaker (HapticsTweaker warns you when Tweaks55 rumble settings fight with it). Enhancements also has reminders and a break timer, which can cover what DrinkWater does.

### Songs & Playlists

Find, download, organize and rate custom songs.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | License&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|:---|
| [BeatSaverDownloader](https://github.com/BeatSaber-Latest-Modpack/BeatSaverDownloader) | MIT | Browse and download songs from BeatSaver in-game. |
| [BeatSaverUpdater](https://github.com/BeatSaber-Latest-Modpack/BeatSaverUpdater) | No license | Alerts you when a map has an update and installs the latest version. |
| [BeatSaverVoting](https://github.com/BeatSaber-Latest-Modpack/BeatSaverVoting) | MIT | Upvote or downvote songs on BeatSaver from in-game. |
| [BetterSongList](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_BetterSongList) | MIT | Adds filters, sorting and a saved state to the base-game song list. |
| [BetterSongList-PlayCount](https://github.com/BeatSaber-Latest-Modpack/BeatSaber-BetterSongList-PlayCount) | MIT | Adds a "Play Count" sort to BetterSongList. |
| [BetterSongList_RandomSort](https://github.com/BeatSaber-Latest-Modpack/BetterSongList_RandomSort) | MIT | Adds a random (shuffled) sort to BetterSongList. |
| [BetterSongSearch](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_BetterSongSearch) | MIT | Search and download songs in-game with many filtering and sorting options. |
| [BetterSort](https://github.com/BeatSaber-Latest-Modpack/BetterSort) | MIT | Adds accuracy and last-played sorts to BetterSongList. |
| [CustomCampaigns](https://github.com/BeatSaber-Latest-Modpack/BeatSaberCustomCampaigns) | MIT | Play user-made campaigns. |
| [DiTails](https://github.com/BeatSaber-Latest-Modpack/DiTails) | MIT | Shows extra map details (large cover, hash, BeatSaver description) and lets you vote from the menu. |
| [LevelListExtension](https://github.com/BeatSaber-Latest-Modpack/levelListExtension) | No license | Shows your high score and other map info directly in the song list. |
| [PlaylistManager](https://github.com/BeatSaber-Latest-Modpack/PlaylistManager) | GPL-3.0 | Loads, creates and organizes playlists in-game. |
| [RandomSongPlayer](https://github.com/BeatSaber-Latest-Modpack/RandomSongPlayer) | No license | Downloads a random song from BeatSaver and plays it. |
| [SongRankedBadge](https://github.com/BeatSaber-Latest-Modpack/SongRankedBadge) | MIT | Shows a map's ranked status as a badge in the song list. |

> **Pick one:** BeatSaverDownloader and BetterSongSearch both let you search and download BeatSaver songs in-game.

### Counters & Stats

Track your performance during and after a play.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | License&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|:---|
| [BeatmapScanner](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_BeatmapScanner) | MIT | Analyzes a map's difficulty (star, pass and tech ratings, EBPM and more). |
| [BeatSaviorUI](https://github.com/BeatSaber-Latest-Modpack/BeatSaviorUI) | MIT | Adds detailed stats (accuracy per hand, timing, overswing and more) to the results screen. Nothing is uploaded. |
| [ComboSplitter](https://github.com/BeatSaber-Latest-Modpack/ComboSplitter) | MIT | Splits the combo counter to show the combo of each hand. |
| [Counters+](https://github.com/BeatSaber-Latest-Modpack/CountersPlus) | MIT | Configurable collection of in-game counters (accuracy, misses, notes, progress, etc). |
| [ExpCounter](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_ExpCounter) | MIT | Counters+ counter showing how much BeatLeader XP your current play is worth. |
| [FCPercentage](https://github.com/BeatSaber-Latest-Modpack/FC-Percentage) | MIT | Shows your accuracy as if you had a full combo. |
| [FPS-Counter](https://github.com/BeatSaber-Latest-Modpack/FPS-Counter) | MIT | Shows your in-game FPS, with optional Counters+ integration. |
| [PBOT](https://github.com/BeatSaber-Latest-Modpack/PBOT) | MIT | Shows your personal best accuracy at the same point in the song, so you can compare live. |
| [PerformanceMeter](https://github.com/BeatSaber-Latest-Modpack/PerformanceMeter) | MIT | Graph of your energy, accuracy or cut scores over the map on the results screen. |
| [PPCounter](https://github.com/BeatSaber-Latest-Modpack/PPCounter) | MIT | Counters+ counter showing how much pp your current play is worth on ranked maps. |
| [PPPredictor](https://github.com/BeatSaber-Latest-Modpack/PPPredictor) ([Core](https://github.com/BeatSaber-Latest-Modpack/PPPredictor.Core)) | MIT | Shows how much pp and rank a play could earn on ScoreSaber, BeatLeader and other leaderboards. |
| [SkillProgression](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_SkillProgression) | MIT | Shows where you stand by play style and suggests what to play next to improve. |
| [SliceDetails](https://github.com/BeatSaber-Latest-Modpack/SliceDetails) | MIT | Shows your average cut per angle and grid position in the pause menu and results screen. |
| [SliceVisualizer](https://github.com/BeatSaber-Latest-Modpack/BeatSaber-SliceVisualizer) | MIT | Shows how far off-center each cut is, to help you train accuracy. |
| [SongChartVisualizer](https://github.com/BeatSaber-Latest-Modpack/SongChartVisualizer) | GPL-3.0 | In-game chart of the map's note density and difficulty. |

> **Pick one:** SongChartVisualizer and the BeatSaberPlus Song Chart Visualizer module both show the in-game chart. They are marked as conflicting, so only one will load.

### Streaming & Recording

Tools for streamers and video creators.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | License&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|:---|
| [BeatmapInformation](https://github.com/BeatSaber-Latest-Modpack/BeatmapInformation) | MIT | Displays the current song's info behind the play space or as an overlay. |
| [BSDataPuller](https://github.com/BeatSaber-Latest-Modpack/BSDataPuller) | GPL-3.0 | Sends live map and score data over a WebSocket for overlays such as BSDP-Overlay. Works with multi-PC setups. |
| [Camera2](https://github.com/BeatSaber-Latest-Modpack/CS_BeatSaber_Camera2) | MIT | Advanced desktop cameras with multiple angles, layouts and much more. |
| [Cherry](https://github.com/BeatSaber-Latest-Modpack/Cherry) | MIT | Lightweight Twitch chat song request system. |
| [EnhancedStreamChat](https://github.com/BeatSaber-Latest-Modpack/EnhancedStreamChat-v3) | MIT | Shows your Twitch chat in-game, in menus and during play, with emotes and emoji. |
| [HSVLayer](https://github.com/Loloppe/BeatSaber_HSVLayer) | MIT | Changes the display layer of cut scores so they stay visible with UI hidden. |
| [HttpPlayButtonStatus](https://github.com/BeatSaber-Latest-Modpack/HttpPlayButtonStatus) | MIT | Sends a play-button event through HttpSiraStatus, for OBS scene-control scripts. |
| [HttpSiraStatus](https://github.com/BeatSaber-Latest-Modpack/HttpSiraStatus) | MIT | Publishes live game state over HTTP and WebSocket for stream overlays and external tools. |
| [HttpStatusExtention](https://github.com/BeatSaber-Latest-Modpack/HttpStatusExtention) | MIT | Adds ranked map info and live ScoreSaber, BeatLeader and AccSaber pp/AP to HttpSiraStatus. |
| [ImBlindedByTheLights](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_ImBlindedByTheLights) | MIT | Static lights only in VR or only on desktop. |
| [wipbot](https://github.com/BeatSaber-Latest-Modpack/wipbot) | MIT | Adds a !wip chat command so viewers can send you work-in-progress maps to play. |

> **Overlap:** HttpSiraStatus, BSDataPuller and the BeatSaberPlus Song Overlay module all send live game data to overlays. They can run together, but you usually only need the one your overlay reads (BeatSaberPlus warns in chat when it sees more than one, for performance reasons).

> **Overlap:** BeatSaberPlus has its own Chat and Chat Request modules. Use EnhancedStreamChat and Cherry or the BeatSaberPlus modules, not both.

### Cosmetics

Change how the game looks.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | License&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|:---|
| [BeatSaberTheater](https://github.com/BeatSaber-Latest-Modpack/BeatSaberTheater) | GPL-3.0 | Plays music videos in the background of maps (successor to Cinema). |
| [BetterLegacyLights](https://github.com/BeatSaber-Latest-Modpack/BetterLegacyLights) | MIT | Brings back the original static lights look on V1 and V2 environments. |
| [CustomAvatars](https://github.com/BeatSaber-Latest-Modpack/BeatSaberCustomAvatars) | LGPL-3.0 | Custom player models for body presence, with full-body tracking support and a mirror. |
| [CustomBackgrounds](https://github.com/BeatSaber-Latest-Modpack/CustomBackgrounds) | MIT | Custom skybox images in the menu and in game, with rotation and scale. |
| [CustomBanners](https://github.com/Loloppe/CustomBanners) | MIT | Replaces the main menu banners with your own images. |
| [CustomMenuMusic](https://github.com/BeatSaber-Latest-Modpack/CustomMenuMusic) | MIT | Plays your own .ogg songs as menu music, with a "Now Playing" display. |
| [CustomNotes](https://github.com/BeatSaber-Latest-Modpack/BeatSaberCustomNotes) | MIT | Replaces the default notes with custom models. |
| [CustomPillows](https://github.com/BeatSaber-Latest-Modpack/CustomPillows) | MIT | Decorates the menu with pillows printed with your own images. |
| [CustomPlatforms](https://github.com/BeatSaber-Latest-Modpack/CustomPlatforms) | GPL-3.0 | Replaces the platform and environment with custom ones, also in the menu. |
| [CustomSaberColors](https://github.com/qqrz997/CustomSaberColors) | MIT | Sets your saber colors separately from the note colors. |
| [CustomSabersLite](https://github.com/BeatSaber-Latest-Modpack/CustomSabersLite) | GPL-3.0 | Replaces the default sabers with custom sabers. |
| [CustomWalls](https://github.com/BeatSaber-Latest-Modpack/BeatSaberCustomWalls) | MIT | Replaces the wall materials and meshes, and can hide the wall frame. |
| [DebrisTweaks](https://github.com/BeatSaber-Latest-Modpack/DebrisTweaks) | MIT | Customizes note debris: size, lifetime, speed, gravity, or turns it off. |
| [Greetings](https://github.com/BeatSaber-Latest-Modpack/Greetings) | MIT | Plays a video when the game starts or exits, or on demand. |
| [HideTheGradient](https://github.com/BeatSaber-Latest-Modpack/HideTheGradient) | MIT | Removes the gradient background added to older environments. |
| [HideTheLogo](https://github.com/TheBlackParrot/HideTheLogo) | MIT | Hides the Beat Saber logo in the main menu. |
| [HideThePanels](https://github.com/BeatSaber-Latest-Modpack/HideThePanels) | MIT | Hides panels and buttons you don't use in the main menu. |
| [HitScoreVisualizer](https://github.com/BeatSaber-Latest-Modpack/HitScoreVisualizer) | MIT | Colors and customizes the score popups when you hit notes. |
| [ImageCoverExpander](https://github.com/BeatSaber-Latest-Modpack/ImageCoverExpander) | MIT | Expands the song cover to fill the level details panel. |
| [ImageFactory](https://github.com/BeatSaber-Latest-Modpack/ImageFactory) | MIT | Place and customize your own images around the game. |
| [KeepMyOverridesPls](https://github.com/qqrz997/KeepMyOverridesPls) | MIT | Stops the game from disabling your environment and color scheme overrides. |
| [MenuCoverColors](https://github.com/nicoco007/MenuCoverColors) | MIT | Colors the menu environment from the selected map's cover art. |
| [MenuFloaters](https://github.com/BeatSaber-Latest-Modpack/MenuFloaters) | MIT | Changes the number, color and placement of the floating notes in the menu. |
| [MenuSaberColors](https://github.com/qqrz997/MenuSaberColors) | No license | Colors your menu pointers with your selected color scheme. |
| [MenuSelector](https://github.com/BeatSaber-Latest-Modpack/MenuSelector) | MIT | Switch between the built-in main menu environments. |
| [NullponSpectrum](https://github.com/BeatSaber-Latest-Modpack/NullponSpectrum) | MIT | Adds audio visualizers around the play area that move with the music. |
| [Nya](https://github.com/BeatSaber-Latest-Modpack/Nya) | MIT | Shows cute anime images from various web APIs in-game. |
| [ParticleOverdrive](https://github.com/BeatSaber-Latest-Modpack/BeatSaber-ParticleOverdrive) | ISC | Adjusts slash, clash, explosion and wall particles, dust and camera noise. |
| [PitchBlack](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_PitchBlack) | MIT | Turns off environment lighting events and effects for a dark, static environment. |
| [SaberRandomizer](https://github.com/BeatSaber-Latest-Modpack/SaberRandomizer) | MIT | Picks one of your custom sabers at random every time you play. |
| [SoundReplacer](https://github.com/BeatSaber-Latest-Modpack/SoundReplacer) | MIT | Replaces hit, miss, click, level cleared/failed sounds and menu music. |
| [Technicolor](https://github.com/BeatSaber-Latest-Modpack/Technicolor) | MIT | Rainbow colors for lights, notes, walls, sabers and bombs (uses Chroma). |

> **Overlap:** CustomMenuMusic, SoundReplacer's menu music option and the BeatSaberPlus Menu Music module all replace the menu music. Use only one of them.
>
> **Overlap:** Tweaks55 and the BeatSaberPlus Game Tweaker module can also turn off cut, wall, clash and world particles and camera noise. If you use ParticleOverdrive, set particles in one place only.
>
> **Overlap:** DebrisTweaks, Tweaks55 ("Disable Debris") and the BeatSaberPlus Game Tweaker module can all turn off note debris. Set it in one place only.
>
> **Overlap:** BetterLegacyLights, Tweaks55's static lights toggle and PitchBlack all change environment lights. Use only one of them for static lights.
>
> **Overlap:** Technicolor's rainbow saber style replaces the colors set by CustomSaberColors. Leave Technicolor's sabers off if you use CustomSaberColors.
>
> **Overlap:** MenuCoverColors and Tweaks55's "Menu lighting color" both set the menu environment colors. Use one of them.
>
> **Overlap:** MenuFloaters ("Disable Default Piles") and CustomBackgrounds (hide menu notes and the pile of notes) both hide the menu's notes. Set it in one of them.

### Leaderboards

Integrations with external leaderboard services.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | License&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|:---|
| [AccSaber](https://github.com/BeatSaber-Latest-Modpack/accsaber-reloaded-plugin) | GPL-3.0 | Leaderboards for AccSaber Reloaded, focused on accuracy maps. |
| [BeatLeader](https://github.com/BeatSaber-Latest-Modpack/beatleader-mod) | MIT | BeatLeader leaderboard with replays and ranked maps. |
| [Hitbloq](https://github.com/BeatSaber-Latest-Modpack/Hitbloq) | GPL-3.0 | Leaderboards for community-made map pools. |
| [PlayFirstSubmitLater](https://github.com/BeatSaber-Latest-Modpack/PlayFirstSubmitLater) | No license | Choose after a play whether to submit your score, and block failed No Fail scores. |
| [ScoreSaber](https://github.com/BeatSaber-Latest-Modpack/pc-mod) | MIT | Official ScoreSaber leaderboard and ranked pp system. |

### Utilities & Performance

Quality-of-life, tweaks and performance improvements.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | License&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|:---|
| [BeatSaberPlus Suite](https://github.com/BeatSaber-Latest-Modpack/BeatSaberPlus) | MIT | All-in-one suite: stream chat, emote rain, chat requests, menu music, Multiplayer+ and more. |
| [Enhancements](https://github.com/BeatSaber-Latest-Modpack/Enhancements) | No license | Adds an in-game clock, reminders, break timer and separate volume controls. |
| [GottaGoFast](https://github.com/BeatSaber-Latest-Modpack/CS_BeatSaber_GottaGoFast) | MIT | Greatly cuts load times when starting, restarting and leaving songs. |
| MaybeStutterFix | - | Stops the audio sync from hard-snapping song time on small drifts, which can cause stutters. |
| MemoryMinimizer | - | Downscales custom song covers to save memory, and can let garbage collection run while paused. |
| [ModelMenu](https://github.com/BeatSaber-Latest-Modpack/ModelMenu) | MIT | Browse and download sabers, avatars, platforms, notes, walls and more from ModelSaber in-game. |
| [ModsTabSorter](https://github.com/BeatSaber-Latest-Modpack/ModsTabSorter) | MIT | Lets you reorder the entries in the MODS tab of the song selection menu. |
| [Scribble](https://github.com/BeatSaber-Latest-Modpack/Scribble) | MIT | Lets you draw in 3D in the game scene. |
| [SimpleClock](https://github.com/BeatSaber-Latest-Modpack/SimpleClock) | MIT | Simple HUD clock using your system time and format. |
| [TakeMeToResults](https://github.com/BeatSaber-Latest-Modpack/TakeMeToResults) | GPL-3.0 | Adds a button that skips straight to the results screen. |
| [Tweaks55](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_Tweaks55) | MIT | Collection of small tweaks (bomb color, disable debris, particles, and more). |

> **Overlap:** Enhancements already has a configurable in-game clock. Use SimpleClock or the Enhancements clock, not both.

## Updates & Compatibility

- Plugins are maintained with the goal of supporting the latest Beat Saber release.
- Dependencies are included whenever required.
- Outdated or incompatible plugins may be updated, replaced, or temporarily removed.
- Plugin availability depends on compatibility with the current game version.
- The installer uses the official BeatMods version of a plugin once it is verified to work with the modpack, and the modpack version until then. Other BeatMods versions can still be chosen, but they might not be compatible with the modpack plugins.

## How Plugins Are Updated & Tested

Most of the updates in this modpack are made with the help of Claude (Anthropic's AI assistant).

### Versioning

Each fork is versioned as `<upstream version>+modpack.N` (for example `1.2.0+modpack.1`) and targets game version 1.46.0. The plugin's manifest id is left unchanged. When the original author publishes an update on BeatMods, the installer keeps using the modpack version until the BeatMods version is verified to work with the rest of the modpack, since the forks include fixes that other modpack plugins may rely on. You can choose the BeatMods version instead, but it might not be compatible with the rest of the modpack.

Plugins that need no changes are built from the original project instead of a fork (Heck, CustomJSONData and CameraUtils, for example). Their names link to that project in the tables above, and they keep their original version number and game version. The game may log that they were made for an older version, which is expected.

### Testing

Testing happens in stages, and each stage only runs on what passed the one before it.

**Stage 1: Load test (automated)**

- Every plugin is rebuilt from a clean state
- Every manifest is checked for errors, missing dependencies, and version problems
- Every Harmony patch and reflection target is checked against the 1.47.0 game code
- Every plugin is booted on its own on a clean copy of the game, then the full pack is booted together, and the logs are checked for errors

**Stage 2: Smoke test (automated)**

Each plugin's main feature is tested once, in dependency order. These checks are automated (settings pages, auto-played test maps, screenshots), including a fully automated test that checks that most plugins' settings work as intended.

**Stage 3: Installer test**

Before each release, the installer is run on a fresh install of Beat Saber 1.47.0, and the game is checked to load the installed plugins with no errors.

**Stage 4: VR test**

The pack is given a short, minimal test in VR, on a debug build of Beat Saber and on a normal install:

- Starting a map, quitting it, and reaching the end of it
- Submitting a score and watching a ScoreSaber and BeatLeader replay
- Checking that visuals and audio look and sound right
- Playing a map in multiplayer and campaign
- Doing an internal-restart
- Repeat the 4 steps above
- Exiting the game

These are basic tests, not full coverage of every feature. If something doesn't work, please report it (see below).

### Upstream Changes

Upstream repositories are checked by hand every week. The check walks each fork's full chain of parent repositories up to the original project and flags new commits worth pulling into the modpack.

## Feedback & Requests

Have a feature idea, found a bug, or want a plugin added? Contact **Loloppe** on Discord.

## Disclaimer

This organization is an unofficial, community-maintained collection of Beat Saber mods and libraries.

All plugins remain the property of their respective authors. Credit goes to the original developers and contributors.

This project is not affiliated with, endorsed by, or associated with Beat Games or Meta.

Please support the original mod developers whenever possible.
