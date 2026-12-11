# Beat Saber – Latest Modpack

A collection of Beat Saber mods, plugins, and libraries maintained and updated for the **latest version of Beat Saber**.

The goal of this organization is to make it easier to get a fully functional modded Beat Saber setup without having to manually search for, download, and update individual plugins and their dependencies.

## Download

**Game version: Beat Saber 1.47.0.** This modpack is built for Beat Saber 1.47.0 only.

### Installer (coming soon)

A standalone installer is in development at [BeatSaber-Latest-Modpack/Installer](https://github.com/BeatSaber-Latest-Modpack/Installer). It is not released yet. Once available, it will:

- Find your Beat Saber folder automatically
- Let you pick which plugins to install, and bring in their dependencies
- Warn you when two selected plugins overlap or conflict
- Install the modpack version of each plugin by default, with the option to pick the official BeatMods version instead (with a warning, since BeatMods plugins might not be compatible with the modpack plugins)

It runs on Windows. Linux (Proton) support works but has not been tested in-game yet.

Always keep a backup of your existing `Plugins`, `Libs`, and `UserData` folders before installing or updating.

## Included Plugins

The following plugins and libraries are currently included in the modpack. Names link to the fork in this organization, or to the original project when no fork exists.

### Core Libraries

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
| [ChatPlexSDK](https://github.com/BeatSaber-Latest-Modpack/ChatPlexSDK_BS) ([Core](https://github.com/BeatSaber-Latest-Modpack/ChatPlexSDK)) | Shared SDK required by the BeatSaberPlus modules. |
| [CatCore](https://github.com/BeatSaber-Latest-Modpack/CatCore) | Shared Twitch chat connection used by stream mods like EnhancedStreamChat and Cherry. |
| [QuickOutline](https://github.com/BeatSaber-Latest-Modpack/QuickOutline) | Unity outline effect used by HighlightBombs (built into its DLL). |

### Third-Party Libraries

General .NET and web API libraries bundled because mods need them.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|
| [IniParser](https://github.com/rickyah/ini-parser) | Reads and writes INI configuration files. |
| [protobuf-net](https://github.com/protobuf-net/protobuf-net) | Fast Protocol Buffers serialization (used by SongDetailsCache). |
| System.IO.Compression | .NET library for compressing and decompressing streams. |
| System.IO.Compression.FileSystem | .NET library for working with ZIP files on disk. |
| [BeatSaverSharp](https://github.com/lolPants/BeatSaverSharp) | C# client for the BeatSaver API. |
| ScoreSaberSharp | C# client for the ScoreSaber API. |
| [websocket-sharp](https://github.com/sta/websocket-sharp) | C# WebSocket client and server library (used by PPPredictor and BSDataPuller). |
| [Yoga](https://github.com/reactive-platform/yoga-binding) | Layout engine used by the Reactive UI libraries. |
| DynamicBone | Bone physics (hair, cloth, tails) used by Custom Avatars. |
| FinalIK | Inverse kinematics used by Custom Avatars to pose the body from your controllers and trackers. |
| OpenVR | SteamVR API bindings used by AlternativePlay for trackers. |
| Unity.XR.Hands | Unity hand tracking package used by Custom Avatars. |

### Custom Map Support

Frameworks that let mappers go beyond the base game. They only activate on maps that require them.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|
| [Heck](https://github.com/BeatSaber-Latest-Modpack/Heck) | Core of the Heck suite: track animation and map-recommended settings. |
| [NoodleExtensions](https://github.com/BeatSaber-Latest-Modpack/Heck) | Precise control over note and wall position, movement and animation. |
| [CustomJSONData](https://github.com/BeatSaber-Latest-Modpack/CustomJSONData) | Allows arbitrary custom data in map files, required by the Heck suite. |
| [Chroma](https://github.com/BeatSaber-Latest-Modpack/Heck) | Colors notes, walls, bombs and lights, and lets maps restyle environments. |
| [LookupID](https://github.com/BeatSaber-Latest-Modpack/Heck) | Small native helper used by the Heck suite for fast ID lookups. |
| [MappingExtensions](https://github.com/Kylemc1413/MappingExtensions) | Older mapping framework for off-grid notes, precise walls and more. |

### Gameplay

Mods that change or improve how the game plays.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|
| [ClearMind](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_ClearMind) | Hides non-gameplay V3 walls or makes walls transparent. |
| [IntroSkip](https://github.com/BeatSaber-Latest-Modpack/Intro-Skip) | Skips long empty intros and outros in songs. |
| [JDFixer](https://github.com/BeatSaber-Latest-Modpack/JDFixer) | Forces your preferred jump distance or reaction time across all maps. |
| [FocusMod](https://github.com/BeatSaber-Latest-Modpack/CS_BeatSaber_FocusMod) | Hides your score (or the whole HUD) except during breaks, so you can focus on the notes. |
| [NoteCutGuide](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_NoteCutGuide) | Adds a guide line to arrow notes showing the cut direction. |
| [MorePreciseNoteJumpDuration](https://github.com/BeatSaber-Latest-Modpack/MorePreciseNoteJumpDuration) | Lets you set the fixed note jump duration (reaction time) more precisely. |
| [PracticePlugin](https://github.com/BeatSaber-Latest-Modpack/PracticePlugin) | Practice Mode speed control (10% to 500%), seek bar and section looping. |
| [HighlightBombs](https://github.com/BeatSaber-Latest-Modpack/HighlightBombs) | Adds an outline to bombs so they stand out in dark environments (uses QuickOutline). |
| [Claws](https://github.com/BeatSaber-Latest-Modpack/BeatSaber-Claws) | Hard modifier that shrinks your sabers to 0.3 m and changes the grip. |
| [SquatToBegin](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_SquatToBegin) | Makes you do a set number of squats before a level starts or resumes. |
| [FailButton](https://github.com/BeatSaber-Latest-Modpack/FailButton) | Adds a button to the pause menu that fails the level. |
| [AlternativePlay](https://github.com/BeatSaber-Latest-Modpack/AlternativePlay) | New play styles (Darth Maul, Beat Spear, Nunchaku, Flail) and modifiers such as One Color, No Arrows and No Sliders. |
| [NoteMode](https://github.com/BeatSaber-Latest-Modpack/NoteMode) | Note modifiers: remove one color, one color, no arrows, all chains or arcs, and the old bomb behavior. |
| [TrickSaber](https://github.com/BeatSaber-Latest-Modpack/TrickSaber) | Spin and throw your sabers with configurable controller buttons. |

> **Overlap:** Tweaks55 also has a "Make Walls Transparent" option. If that is all you need from ClearMind, use only one of them.
>
> **Overlap:** AlternativePlay and NoteMode both have One Color and No Arrows modifiers. Turn each one on in only one of them. NoteMode's Remove Red and Remove Blue were made to go with AlternativePlay's play styles.

### Comfort & Controls

Mods for adjusting your setup, controllers and play space.

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|
| [EasyOffset](https://github.com/BeatSaber-Latest-Modpack/EasyOffset) | Easy and precise controller offset (saber position and rotation) adjustment. |
| [Height](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_Height) | Set an exact player height and finer room offset and rotation steps. |
| [SmoothedController](https://github.com/BeatSaber-Latest-Modpack/BeatSaber_SmoothedController) | Smooths controller movement in menus so the UI is easier to use. |
| [PauseKey](https://github.com/BeatSaber-Latest-Modpack/PauseKey) | Lets you set a custom key to pause the game. |
| [StepBackWall](https://github.com/BeatSaber-Latest-Modpack/StepBackWall) | Brings back the "Step Back" wall that warns you when you leave the play area. |
| [HapticsTweaker](https://github.com/BeatSaber-Latest-Modpack/HapticsTweaker) | Fine control over controller vibration for cuts, walls, saber clashes and more. |
| [WaitHoldUp](https://github.com/BeatSaber-Latest-Modpack/WaitHoldUp) | Opens the pause menu as soon as a map loads, so you start when you are ready. |
| [BetterPause](https://github.com/BeatSaber-Latest-Modpack/BetterPause) | Customizable pause menu: colors, mapper name, button styles and more. |
| [IForgor](https://github.com/BeatSaber-Latest-Modpack/IForgor) | Shows the last notes and your saber angles in the pause menu, so you know how to resume. |
| [FasterScroll](https://github.com/BeatSaber-Latest-Modpack/FasterScroll) | Faster song list scrolling with a custom acceleration curve and rumble. |
| [SmallMenu](https://github.com/BeatSaber-Latest-Modpack/BeatSaberSmallMenu) | Makes the main menu smaller again. |
| [DrinkWater](https://github.com/BeatSaber-Latest-Modpack/DrinkWater) | Reminds you to drink water during play sessions. |

> **Overlap:** Tweaks55 has a song list scroll speed option and custom rumble. Leave them at their defaults if you use FasterScroll or HapticsTweaker (HapticsTweaker warns you when Tweaks55 rumble settings fight with it). Enhancements also has reminders and a break timer, which can cover what DrinkWater does.

### Songs & Playlists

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
| [RandomSongPlayer](https://github.com/BeatSaber-Latest-Modpack/RandomSongPlayer) | Downloads a random song from BeatSaver and plays it. |
| [SongRankedBadge](https://github.com/BeatSaber-Latest-Modpack/SongRankedBadge) | Shows a map's ranked status as a badge in the song list. |
| [BetterSort](https://github.com/BeatSaber-Latest-Modpack/BetterSort) | Adds accuracy and last-played sorts to BetterSongList. |
| [BetterSongList-PlayCount](https://github.com/BeatSaber-Latest-Modpack/BeatSaber-BetterSongList-PlayCount) | Adds a "Play Count" sort to BetterSongList. |
| [BetterSongList_RandomSort](https://github.com/BeatSaber-Latest-Modpack/BetterSongList_RandomSort) | Adds a random (shuffled) sort to BetterSongList. |

> **Pick one:** BeatSaverDownloader and BetterSongSearch both let you search and download BeatSaver songs in-game.

### Counters & Stats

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
| [SliceDetails](https://github.com/BeatSaber-Latest-Modpack/SliceDetails) | Shows your average cut per angle and grid position in the pause menu and results screen. |
| [ComboSplitter](https://github.com/BeatSaber-Latest-Modpack/ComboSplitter) | Splits the combo counter to show the combo of each hand. |
| [PerformanceMeter](https://github.com/BeatSaber-Latest-Modpack/PerformanceMeter) | Graph of your energy, accuracy or cut scores over the map on the results screen. |
| [SongChartVisualizer](https://github.com/BeatSaber-Latest-Modpack/SongChartVisualizer) | In-game chart of the map's note density and difficulty. |
| [BeatSaviorUI](https://github.com/BeatSaber-Latest-Modpack/BeatSaviorUI) | Adds detailed stats (accuracy per hand, timing, overswing and more) to the results screen. Nothing is uploaded. |

> **Pick one:** SongChartVisualizer and the BeatSaberPlus Song Chart Visualizer module both show the in-game chart. They are marked as conflicting, so only one will load.

### Streaming & Recording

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
| [BSDataPuller](https://github.com/BeatSaber-Latest-Modpack/BSDataPuller) | Sends live map and score data over a WebSocket for overlays such as BSDP-Overlay. Works with multi-PC setups. |

> **Overlap:** HttpSiraStatus, BSDataPuller and the BeatSaberPlus Song Overlay module all send live game data to overlays. They can run together, but you usually only need the one your overlay reads (BeatSaberPlus warns in chat when it sees more than one, for performance reasons).

> **Overlap:** BeatSaberPlus has its own Chat and Chat Request modules. Use EnhancedStreamChat and Cherry or the BeatSaberPlus modules, not both.

### Cosmetics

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
| [BeatSaberTheater](https://github.com/BeatSaber-Latest-Modpack/BeatSaberTheater) | Plays music videos in the background of maps (successor to Cinema). |
| [Greetings](https://github.com/BeatSaber-Latest-Modpack/Greetings) | Plays a video when the game starts or exits, or on demand. |
| [ImageFactory](https://github.com/BeatSaber-Latest-Modpack/ImageFactory) | Place and customize your own images around the game. |
| [ImageCoverExpander](https://github.com/BeatSaber-Latest-Modpack/ImageCoverExpander) | Expands the song cover to fill the level details panel. |
| [SoundReplacer](https://github.com/BeatSaber-Latest-Modpack/SoundReplacer) | Replaces hit, miss, click, level cleared/failed sounds and menu music. |
| [MenuSelector](https://github.com/BeatSaber-Latest-Modpack/MenuSelector) | Switch between the built-in main menu environments. |
| [ParticleOverdrive](https://github.com/BeatSaber-Latest-Modpack/BeatSaber-ParticleOverdrive) | Adjusts slash, clash, explosion and wall particles, dust and camera noise. |
| [CustomAvatars](https://github.com/BeatSaber-Latest-Modpack/BeatSaberCustomAvatars) | Custom player models for body presence, with full-body tracking support and a mirror. |
| [CustomPlatforms](https://github.com/BeatSaber-Latest-Modpack/CustomPlatforms) | Replaces the platform and environment with custom ones, also in the menu. |
| [CustomWalls](https://github.com/BeatSaber-Latest-Modpack/BeatSaberCustomWalls) | Replaces the wall materials and meshes, and can hide the wall frame. |
| [CustomBackgrounds](https://github.com/BeatSaber-Latest-Modpack/CustomBackgrounds) | Custom skybox images in the menu and in game, with rotation and scale. |
| [CustomPillows](https://github.com/BeatSaber-Latest-Modpack/CustomPillows) | Decorates the menu with pillows printed with your own images. |
| [CustomSaberColors](https://github.com/BeatSaber-Latest-Modpack/CustomSaberColors) | Sets your saber colors separately from the note colors. |
| [SaberRandomizer](https://github.com/BeatSaber-Latest-Modpack/SaberRandomizer) | Picks one of your custom sabers at random every time you play. |
| [MenuSaberColors](https://github.com/BeatSaber-Latest-Modpack/MenuSaberColors) | Colors your menu pointers with your selected color scheme. |
| [MenuCoverColors](https://github.com/BeatSaber-Latest-Modpack/BS_MenuCoverColors) | Colors the menu environment from the selected map's cover art. |
| [MenuFloaters](https://github.com/BeatSaber-Latest-Modpack/MenuFloaters) | Changes the number, color and placement of the floating notes in the menu. |
| [HideTheLogo](https://github.com/BeatSaber-Latest-Modpack/HideTheLogo) | Hides the Beat Saber logo in the main menu. |
| [HideThePanels](https://github.com/BeatSaber-Latest-Modpack/HideThePanels) | Hides panels and buttons you don't use in the main menu. |
| [Technicolor](https://github.com/BeatSaber-Latest-Modpack/Technicolor) | Rainbow colors for lights, notes, walls, sabers and bombs (uses Chroma). |
| [BetterLegacyLights](https://github.com/BeatSaber-Latest-Modpack/BetterLegacyLights) | Brings back the original static lights look on V1 and V2 environments. |
| [DebrisTweaks](https://github.com/BeatSaber-Latest-Modpack/DebrisTweaks) | Customizes note debris: size, lifetime, speed, gravity, or turns it off. |
| [NullponSpectrum](https://github.com/BeatSaber-Latest-Modpack/NullponSpectrum) | Adds audio visualizers around the play area that move with the music. |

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

| Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp; | Description<img width="5000" height="0" src="https://github.githubassets.com/images/spinners/octocat-spinner-32.gif"> |
|:---|:---|
| [ScoreSaber](https://github.com/BeatSaber-Latest-Modpack/pc-mod) | Official ScoreSaber leaderboard and ranked pp system. |
| [BeatLeader](https://github.com/BeatSaber-Latest-Modpack/beatleader-mod) | BeatLeader leaderboard with replays and ranked maps. |
| [AccSaber](https://github.com/BeatSaber-Latest-Modpack/accsaber-reloaded-plugin) | Leaderboards for AccSaber Reloaded, focused on accuracy maps. |
| [Hitbloq](https://github.com/BeatSaber-Latest-Modpack/Hitbloq) | Leaderboards for community-made map pools. |
| [PlayFirstSubmitLater](https://github.com/BeatSaber-Latest-Modpack/PlayFirstSubmitLater) | Choose after a play whether to submit your score, and block failed No Fail scores. |

### Utilities & Performance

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
| [SimpleClock](https://github.com/BeatSaber-Latest-Modpack/SimpleClock) | Simple HUD clock using your system time and format. |
| [ModelMenu](https://github.com/BeatSaber-Latest-Modpack/ModelMenu) | Browse and download sabers, avatars, platforms, notes, walls and more from ModelSaber in-game. |
| MaybeStutterFix | Stops the audio sync from hard-snapping song time on small drifts, which can cause stutters. |
| MemoryMinimizer | Downscales custom song covers to save memory, and can let garbage collection run while paused. |

> **Overlap:** Enhancements already has a configurable in-game clock. Use SimpleClock or the Enhancements clock, not both.

## Updates & Compatibility

- Plugins are maintained with the goal of supporting the latest Beat Saber release.
- Dependencies are included whenever required.
- Outdated or incompatible plugins may be updated, replaced, or temporarily removed.
- Plugin availability depends on compatibility with the current game version.
- The installer gives priority to the modpack versions of plugins. Official BeatMods versions can still be chosen, but they might not be compatible with the modpack plugins.

## How Plugins Are Updated & Tested

Most of the updates in this modpack are made with the help of Claude (Anthropic's AI assistant).

### Versioning

Each fork is versioned as `<upstream version>+modpack.N` (for example `1.2.0+modpack.1`) and targets game version 1.47.0. The plugin's manifest id is left unchanged. When the original author publishes an update on BeatMods, the installer still gives priority to the modpack version, since the forks include fixes that other modpack plugins may rely on. You can choose the BeatMods version instead, but it might not be compatible with the rest of the modpack.

### Testing

Testing happens in stages, and each stage only runs on what passed the one before it.

**Stage 1: Load test (automated)**

- Every plugin is rebuilt from a clean state
- Every manifest is checked for errors, missing dependencies, and version problems
- Every Harmony patch and reflection target is checked against the 1.47.0 game code
- Every plugin is booted on its own on a clean copy of the game, then the full pack is booted together, and the logs are checked for errors

**Stage 2: Smoke test**

Each plugin's main feature is tested once, in dependency order. Most of these checks are automated where possible (settings pages, auto-played test maps, screenshots). Score submission, VR, and visual or audio feel are still checked by hand.

**Stage 3: VR playthrough**

The full pack is played in VR on a debug build of the game, a fresh install of the debug build, and a normal fresh install, covering a basic playthrough:

- Starting a song, failing it, and reaching the end of it
- Submitting a score and watching a replay
- Using the internal restart (soft restart of the game)
- Playing and finishing a multiplayer match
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
