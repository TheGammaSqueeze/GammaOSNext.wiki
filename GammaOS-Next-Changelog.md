## v1.4.4 (October 2026)

New in this release: Screen Calibration for the RG DS and RG DS Plus, a way to hide games from the lists, a System settings page in DraStic-nano, and the low latency audio path on the RG DS. Most of the release is bug fixes: system updates can no longer leave a device that does not boot, the DS microphone no longer chops or distorts, Hotel Dusk and Pokemon Ranger render correctly, the ES-DE theme engine from 1.4.2 renders themes the way ES-DE does, PICO-8 carts show up in the PICO-8 system, and the RG DS and RG DS Plus get kernel fixes for SD cards, touch on some Plus units and powering off after trying ROCKNIX. Build lineage-21.0-20261002.

### New

- **Screen Calibration (RG DS and RG DS Plus).** Display > Screen Calibration sets brightness, contrast, saturation, hue and red, green and blue levels for each screen separately, with a live preview, Copy Top Screen to Bottom and a Reset for each screen. The existing LiveDisplay colour calibration is applied by Android's compositor, which DS games in DraStic-nano bypass; Screen Calibration is applied by the display controller itself, so it reaches DS games too, and it holds from the boot logo onwards.
- **Hide games without deleting them.** A game's options gain Hide Game, which takes it out of the game lists, Recently Played and search. Game Settings > Hidden Games lists everything you have hidden so you can bring it back.
- **DraStic-nano System settings page.** The in-game menu gains a System tab like DraStic's own: Nickname, Birthday, Language for multi-language games (moved here from General), Favorite Color, Slot-2 Cartridge, Always use System Time for RTC and a Custom Clock. Until now these could only be set in the DraStic app; your existing DraStic settings for them are imported once.
- **Low latency audio on the RG DS.** The RG DS gets the low latency audio path the RG DS Plus has had since 1.4.2, cutting the delay between a game and its sound. It works with headphones too: the low latency stream follows the headphone output instead of always using the speaker, and plugging or unplugging headphones in the middle of a game moves the sound across and switches the speaker off or back on. Before, the speaker was only switched when a sound started or stopped, which the old audio path did on every output change but a low latency stream that stays open does not.

### Fixes: themes and the home

- **ES-DE theme engine fixes.** The ES-DE theme engine added in 1.4.2 read theme files in a different order from ES-DE, so variants, aspect ratio layouts and languages could apply wrongly. Slate piled its text into a corner, the Analogue OS Menu tiles overlapped, images in themes such as Art Book Next were drawn upside down, and game art was missing when the theme asked for a cover, box or fan art type. Horizontal game lists now scroll with left and right, grid background and selector images are drawn, and the search keyboard shows its letters instead of solid blocks.
- **App icons no longer turn black after using an app.** Since 1.4.2 the home frees its graphics memory while an app runs, to speed up launches on 1 GB devices, but a list that was still open kept pointing at the freed icons. Returning to the home could leave every icon in the open Applications list as a black square, or showing an unrelated picture, until you left the list and came back.
- **DSi slider dialogs respond to touch properly.** Tapping the Back or OK bar of a slider dialog did nothing, and a drag stopped tracking as soon as the finger drifted off the track; both are fixed.
- **Button badges no longer look grainy.** The round X and Y badges on the DSi top screen are drawn as one clean ring instead of a speckled one.

### Fixes: game library

- **PICO-8 carts now appear in the PICO-8 system.** PICO-8 games are usually distributed as .p8.png cartridge images, and the system scan threw away every .png as stray artwork, so these carts never showed up. They are now listed without the file extension, carts saved as .p8 that are really PNG images are recognised, and each cart's own label is used as its cover art on every theme, drawn pixel sharp, with Boxart on or off.

### Fixes: apps and home

- **Apps with background work are no longer closed when you leave them.** Going back to the home closes the app you left, which also stopped work meant to carry on, such as a file manager's FTP server. Apps running a foreground service are now left running; emulators and other apps are still closed as before, and holding Home still closes whatever is in front.
- **Apps are no longer closed while their file picker is open.** On 1 GB devices, an app that opened the Android file picker (the PICO-8 wrapper's zip selection, for example) was closed to free memory while the picker was open, and you were dropped back on the home. The app now stays alive and receives the file you picked.
- **Show All Apps no longer comes up with only Settings.** With Show All Apps on in Applications, the list could show only Settings after a boot, and some app icons were missing, because the app list was built before Android had finished unlocking the user.
- **Select+Volume no longer changes the volume too.** The Select+Volume brightness hotkey changed the volume as well as the brightness inside apps; it now changes only the brightness.

### Fixes: system updates

- **Updates can no longer leave a device that does not boot.** Writes were not checked properly, so a failed write could be reported as done and leave a device that did not start. Every partition an update writes is now read back and checked against the update, a bad write is retried and repaired, the bootloader and boot partitions are saved before they are written and put back if writing them fails, and an update that still cannot complete stops with an error instead of rebooting into a half-written device. This also fixes the crash part way through installing that some RG DS Plus devices hit with the 1.4.3 update.
- **The progress bar shows the whole update.** It restarted for each stage, which made it look further along than it was; it now covers the entire update from download to install.
- **The device no longer sleeps during an update download.** The device or the screen could go to sleep part way through a download.
- **Bootloader and recovery in updates.** Updates that carry the bootloader and recovery could fail part way through flashing them, and an installed build could keep being offered again; both are fixed.

### Fixes: DraStic-nano (DS emulation)

- **Microphone fixes.** Speech through the DS microphone could chop, repeat or distort: DraStic sometimes handed the game audio from an earlier moment when it ran slightly ahead of the microphone, and squared every sample, which crushed quiet speech and clipped loud speech. It also ignored the amplifier gain the game sets, so games such as Brain Age heard speech much quieter than on a real DS. All three are fixed, and Mic Level now defaults to 0, the level speech recognition such as Brain Age's responds to best. Separately, since the low latency audio path in 1.4.2 the microphone stopped working after the first visit to the in-game menu; that is fixed too.
- **The DS birthday and system clock setting reach games.** A DraStic-nano patch forced the firmware birthday to June 6 and the RTC system time option on, whatever DraStic was set to; both now follow your setting. DraStic itself also hands games the birthday one month late, which is corrected. GBA cartridge files for Slot-2 are now kept in the user folder next to your saves, where you can reach them, instead of the private data folder.
- **No more slow motion after fast-forward.** After using the Fast Forward Speed limit added in 1.4.2, heavy scenes could later run at a third of their speed until the next fast-forward toggle.
- **Hotel Dusk no longer flickers or bobs.** Scenes with a character portrait jumped between frames because DraStic rendered each frame with the 3D settings meant for the next one. The 3D settings are now taken at the start of vblank as on the DS.
- **Hotel Dusk with Hi-res 3D no longer crashes.** Loading a state with Hi-res 3D on crashed the game on its first frame, because DraStic's high resolution copy of a small screen capture overran its buffer.
- **Pokemon Ranger's top screen no longer drifts.** The header, map and text boxes on the top screen drifted off position after the slide animations, for example after each Start press. The game reads display registers back that a DS returns as zero, and DraStic returned their last value instead; they now read as zero, as on the hardware. A check across 18 other games showed no change in any of them.

### Fixes: network

- **Network Shares fixes.** Every option was tested against real SMB, NFS, WebDAV and FTP servers. SMB shares could not create files or folders, WebDAV showed a wrong password as an empty share and hid failed transfers, FTP over TLS never connected, switching a share off left it half unmounted for a while, and some connection errors were misreported. All of these are fixed.

### Fixes: RG DS and RG DS Plus

- **Touch now reaches the whole screen on every RG DS Plus.** On some units a touch landed correctly at the left edge and then fell further and further short towards the right, with the far edge unreachable, while other units on the same build were fine. The touch driver replaced the panel's factory calibration with a generic one on units whose stored calibration version was older; the Plus now gets its panel's real configuration, taken from Anbernic's firmware and checked against a working unit. This is separate from the 1.4.3 fix for touch after waking.
- **SD cards that would not boot.** Some microSD cards that wrote and verified fine on a PC left the device stuck in recovery, or worse, read back silently corrupted data, because their fast transfer mode never calibrated properly and the card was left in it anyway. A card is now checked with a real read, and if the fast mode does not work it steps down to a slower mode that does.
- **Reboot and power off after trying ROCKNIX.** A device that had booted ROCKNIX once, from the SD card or internal storage, went completely dark on every reboot or power off afterwards and needed a twelve second power key hold to come back. ROCKNIX's bootloader leaves a saved power rail map in the battery backed power chip that the kernel then replayed; GammaOS now ignores it and clears it on the first boot.
- **Android text too small on the RG DS Plus.** Android's own screens and apps (Settings, Android apps) were drawn at about half the size they should be on the Plus's panels, because the display density was set as if the screens were half as dense as they are. They are now scaled to the panel, so text and controls are about half again as large. The GammaOS home and DraStic-nano are unaffected.
- **Boot logos on the RG DS.** Both screens showed the same boot picture, one of them upside down, because the bootloader handed every screen the first logo it had loaded instead of the one the device tree asked for. Each screen now shows its own logo the right way up and keeps it through the handover to the kernel. The artwork is the RG DS Plus set, scaled for the 640x480 panels.
- **Charging on the RG DS.** The charger now takes up to 3 A from a 5 V / 3 A capable supply, the rate ROCKNIX uses on this hardware, instead of the 1.5 A Anbernic shipped, so a charge from empty takes roughly half the time. Throughout the charge the current is managed against the power chip's own die temperature sensing: it steps down in 500 mA stages if the chip approaches its rated limit and back up as it cools, so the faster rate stays inside what the hardware is built for. In two full charges from empty on the bench the chip never came near the first threshold. The same management runs on the RG DS Plus. The three status LEDs follow the charge state again: green near full, yellow while charging, red when the battery is low.
- **The two RG DS screens run in step at exactly 60 Hz.** The panels ran at 59.85 Hz, 0.15 Hz away from the rate the DS player paces itself at, which dropped one frame every six or seven seconds, and the two screens were about a frame apart. Both now run at 60.000 Hz and start each frame together, so a game spanning both screens no longer tears at the hinge.
- **RG DS right stick bounce.** With the right stick held at an extreme its other axis threw fast spikes that the stock averaging amplified into a visible bounce. A spike filter now removes them while the stick is at the edge, and the stick is read at 500 Hz.
- **No pop from the RG DS speakers when sound starts.** The speaker amplifier is brought up in the staged sequence Anbernic's own kernel uses.

## v1.4.3 (September 2026)

A follow-up to 1.4.2 focused on the RG DS Plus and the DS player: headphones get the low latency audio path, the GPU 3D renderer now matches DraStic's own rasterizer on fine texture detail and shading, touch works the moment the device wakes, the Plus no longer powers off during setup on battery or loses Wi-Fi after sleep, and the Quick Resume loop is gone. The home gains a Boxart Folder on the SD card, vertical arcade folders, your own DS cheat files and per-game performance modes.

### Themes and the home look

- **DS Icons On Tiles.** A DSi theme option keeps each DS game's own cartridge icon on the carousel tile while the scraped box art shows on the top screen.
- **Charging indicator.** The battery icon in the DSi, XMB and Minima status bars shows a lightning bolt while the device is charging, on top of the existing colour change.
- **Control Center gauges.** The CPU and GPU rings now show the clock against the chip's top clock instead of utilisation, and the gauge labels are white so they stay readable however full the ring is.
- **Keyboard prompts on their own line.** Text fields such as Syncthing labels and IDs, the web interface login and system names show their guidance above the typed text instead of cramming both on one line.

### Game library

- **Boxart Folder.** Boxart Scraper gains a folder picker so scraped covers and background art can live on the SD card instead of internal storage; existing art is moved over, and the art follows the card at boot and on hotplug.
- **Clear Boxart per system.** The Game Systems editor gains a Clear Boxart action that deletes a system's downloaded covers and background art.
- **Vertical arcade folders.** VERTICAL, VARCADE, TATE and TateGame folders auto-add and scan as their own Arcade (Vertical) system, with the FBNeo and MAME players, instead of being ignored or folded into MAME.
- **Search finds games in every system.** The global search capped the Games section at the first 80 matches in system order, so games in systems added last (hand-added arcade cores) could never appear on a big library; every match is now considered and the best 250 are shown.
- **Back to the right system after a game.** Quitting a game returns to the system you launched it from, not the tile before it.
- **Screen stays on while scraping.** Artwork scraping no longer lets the device sleep part way through.

### Apps and home

- **Quick Resume toggle.** Game Settings gains a Quick Resume switch, off by default, so booting straight back into your last game is a choice.
- **Holding Back after a Quick Resume always brings the home back.** Leaving a resumed DS game with the Back hold could leave the screen frozen on the last frame with no home, and a reboot resumed the game again (the "quick resume loop"). DraStic-nano no longer faults during its teardown, a fault there can no longer be mistaken for a crashed session, the home ignores a stale overlay flag when no overlay is alive, DraStic-nano picks up controllers that appear after it started, and two resumed sessions in a row without any button press make the next boot land on the home.
- **Mouse mode ends with the app.** If an app quits or crashes while mouse mode is on, the home switches the mode off as soon as it is back, so the d-pad and sticks work again without a power cycle.
- **Mouse mode no longer relaunches or crashes the app.** Switching mouse mode on or off (Select+R1 or the Control Center tile) adds and removes a virtual mouse and touchscreen, which made the display's touch configuration flip and relaunch the foreground app; native games such as Sonic Mania crashed on that relaunch. The virtual devices no longer count towards the display configuration.
- **System Update check speaks plainly.** Checking for updates on a device with no published build no longer shows a curl error code. It reports the software as up to date, and network, server and connection problems are described in plain words with what to try next.

### DraStic-nano (DS emulation)

- **Save folder shown in the menu.** The Save States page names the folders your saves and save states are written to, so a relocated DraStic data folder is visible at a glance.
- **Your own cheat files.** Drop R4 style usrcheat.dat databases into the DraStic cheats folder (default drastic-nano/cheats, or any folder picked in Game Settings > DraStic Cheats Folder) and they are merged with the built-in cheats when a DS game starts. The in-game Cheats page can show built-in and custom cheats separately, and folders from your files are marked.
- **Per-game performance mode.** A per-game override now includes the Performance setting: the game switches to its own mode when it starts, and the global mode you had before comes back when you exit, even after a crash or a reboot mid-game.
- **Fast Forward Speed limit starts at 110 percent.** The cap now runs from 110 percent to 300 percent or Uncapped; the sub-100 slow-motion range is gone, and every frame is still rendered at the capped speed.
- **Fast-forward exits cleanly.** Releasing a capped fast-forward no longer leaves a heavy 3D scene crawling until the next toggle.
- **Volume keys respond at once in heavy scenes.** The volume moves within a few milliseconds of the press even when the system is busy.
- **Experimental settings apply together.** Turning on the GPU 3D renderer and Run-Ahead in the same session no longer crashes the emulator, and GPU 3D and 4x now apply with Threaded 3D off.
- **Mario and Luigi renders correctly on the GPU.** Rooms with many textures no longer lose their walls, floor and characters on the GPU 3D renderer.
- **GPU 3D textures now match the CPU rasterizer pixel for pixel on fine detail.** Games such as Crash of the Titans drew their ferns and flowers with visibly different leaf patterns on the GPU 3D path, because the GPU picked texels from a slightly different position than DraStic's own rasterizer does. The GPU path now walks each polygon's spans exactly the way DraStic does and samples along them, so minified textures come out the same as on the CPU path, at native and hi-res, with no frame rate cost. Lighting and shading match too: the GPU path was rounding its texture modulation and vertex colours one to two levels darker than DraStic, and lit objects such as the ferns two to four levels; both now follow DraStic's arithmetic.
- **Low latency audio on headphones (RG DS Plus).** The DraStic low latency audio path only ever reached the speakers on the Plus, because its jack and its speaker amps were two separate sound cards and the audio HAL's low latency stream is tied to one. The kernel now presents them as a single card fed from one stream, mutes the amps and switches the codec to the headphone output when a plug goes in, and DraStic keeps its low latency sink on the jack instead of falling back to the slower mixer path. The speaker EQ is bypassed while headphones are plugged in, on the low latency path as well.

### Network and Bluetooth

- **Syncthing web interface reachable.** Turning the Web Interface option on now really opens it to your network.
- **Syncthing folders can be picked again.** The folder browser opened from a new Syncthing folder's Path row listed files and had no Select This Folder row, so a folder could not be chosen or saved; the picker is fixed and the whole add, share, pending request and remove flow was verified against a real peer.
- **Bluetooth stays off when you turn it off.** Listing or scanning for devices no longer switches the radio back on behind your back; only the Turn On toggle does.
- **No Bluetooth step in the setup wizard.** A fresh install boots with Bluetooth off; turn it on from Bluetooth & Accessories or the Quick Menu when you want it.
- **Wi-Fi dead after sleep on the RG DS Plus.** The Wi-Fi driver never woke up after the ultra low power sleep, so Wi-Fi looked connected but nothing loaded, then dropped and could not reconnect until a reboot; this is what made scraping fail when the device slept. The driver now resumes with the device and is back online about two seconds after wake.

### System and settings

- **Setup wizard finishes by itself.** After system configuration completes the wizard counts down and moves on, so no one is left guessing which button to press.
- **Setup wizard at 60 fps.** The first-boot wizard and the boot intro no longer stutter at half rate on the RG DS Plus.
- **Touch works right after waking from deep sleep.** In DS games (and on the home) the touchscreen ignored taps for up to ten seconds after a wake. The touch controller was never told the device was asleep: it kept polling a suspended bus, reset itself while the panel was dark, and then took seconds to recalibrate against the lit panel. It now sleeps when the panel goes off and wakes only once the panel is back on, so the first tap after a wake lands.
- **RG DS Plus no longer switches itself off during first time setup on battery.** A freshly flashed device could shut down part way through the setup wizard unless a charger was connected. The kernel's battery driver reported the charge percentage from the real gauge but its low battery level from a stale PMIC register left by the previous firmware; when that register said under one percent, Android saw a critical battery and shut down. The level now follows the real gauge, and critical is only reported when the battery is actually at its cut-off voltage.

## v1.4.2 (September 2026)

A release centred on the built-in DS player and the dual-screen handhelds: DraStic-nano now runs its 3D on the GPU, plays audio with a fraction of the delay, sounds right in the games that lean on the DS audio hardware, and gains per-game settings, undo for quick saves, a fast-forward speed limit and 38 RetroArch shaders. Around it: an ES-DE theme engine, Syncthing built in, a home that returns instantly from a game, first-boot and memory fixes for 1 GB devices, and a long list of DSi theme, media and settings improvements. Build lineage-21.0-20260926.

### Themes and the home look

- **ES-DE theme engine.** A fourth home theme renders real EmulationStation-DE theme sets with their variants, colour schemes and per-game art, with a built-in theme downloader and the Slate theme preinstalled.
- **Startup Menu.** Pick which category or which game system the home opens on at boot, so you can land straight in your Nintendo DS list.
- **Custom accent colour.** The Colour setting gains a Custom entry with a d-pad colour picker that drives the accent in XMB, DSi and Minima live.
- **DSi theme shows each DS game's own icon and title.** DS ROMs without a scraped cover show the icon and name stored in the cartridge, with a Titles From ROM toggle.
- **DSi Background Effect on both screens.** The wallpaper effect picker comes to the DSi home, rendered behind a see-through canvas, name balloon and scroll rail.
- **DSi top screen follows your Colour setting.** Any accent other than Original recolours the top-screen canvas, text and selection frame in its true hue.
- **DSi top screen button legends.** Contextual X and Y prompts (Options, Sort, Pin, Info) sit in the top screen corners, DSi style, in light and dark variants.
- **DSi launch effect plays to the end.** The tile lift, sparkle and white wash complete at 60 fps before a game appears, and the carousel returns to the game you launched.
- **DSi settings pages and scroll bar.** Game Settings and Theme Settings render as lists in the DSi theme, and the scroll bar lands exactly on the last card.
- **Half Resolution options for XMB.** Separate Wave and Clock toggles render just those parts at half size so weaker GPUs keep a full frame rate with sharp text.
- **Boot Sound and Menu Music toggles.** Turn the boot chime off in any theme, and the DSi menu music on or off.
- **Show Battery Percent.** A toggle shows the charge as a number in the Minima status pill and the DSi status bar.
- **New confirmation toast.** Setting, sort and pin confirmations appear as a compact per-theme corner card, and slot into the XMB clock bar as frosted glass.
- **Right-to-left languages and better translations.** Arabic and Hebrew render correctly everywhere, with over 800 translation fixes across all 14 languages.
- **Faster DSi theme.** The DSi home draws far less per frame and holds 60 fps even in power saver mode.
- **Slide clock: pause the game underneath.** A Freeze App Under Clock option pauses the game while the slide clock is up, and the frame behind the clock is pixel-crisp.
- **Slide clock parallax settings.** Parallax on or off, strength and direction replace the raw calibration field.
- **DSi setup wizard polish.** Solid DSi background, 60 fps transitions, a progress bar, centred screens and your chosen language applied before the Wi-Fi step.
- **Minima dialogs page long text.** Network status and connection-test dialogs wrap and page with L and R instead of truncating.

### Game library

- **Show Display Names.** Games list and sort by their scraped or custom name, with a toggle to go back to raw file names.
- **Arcade systems stay separate.** Adding CPS1, FBNeo or MAME no longer pulls in every other arcade folder, and a system with chosen scan folders scans only those.
- **Your own PNG as a system icon.** Press X in the Game Systems icon grid to pick any PNG or JPG as that system's icon.
- **Manual system order sticks.** Reordering systems in the editor is what shows on the home.
- **Live box art reload.** Changes made by the PC GammaOS Boxart Tool appear without restarting the home.
- **English scraped titles.** Scraped names prefer the English region name.

### Apps and home

- **Home returns instantly after a DS game.** The home stays resident during a DraStic-nano session and is back in a fraction of a second when the game ends.
- **Faster app launches on 1 GB devices.** The home frees its GPU memory while a game runs, so RetroArch opens in about 6 seconds instead of up to 22, and Mupen64Plus AE launches straight into the game.
- **Lower idle CPU at a static menu.** The DSi, Minima and ES-DE homes stop redrawing when nothing moves, dropping from about 45 percent of a core to under 3.
- **Landscape-only apps on portrait devices.** Landscape-locked apps such as PPSSPP and Flycast render upright and fill the panel.
- **Install apps from file managers and stores.** Apps that request install permission can install APKs without the unreachable per-app toggle.
- **Device sleeps after the Android Screen Timeout.** The menu and boot intro sleep after the timeout you set in Android.
- **Control Centre virtual mouse tile.** The fifth tile on the RG DS Plus toggles GammaPad's virtual mouse, with the pointer on the top panel.
- **Control Centre brightness sticks.** A brightness change on the Control Centre slider is kept when you return to the menu.
- **Video wallpaper on 1 GB devices.** Clips above 720p are refused on low-memory devices so a wallpaper can no longer drain the device into a reboot.
- **System Information.** The XMB System Information page shows the GammaOS version, Android version and build date.
- **Tidier Quick Settings.** The unused Immersive Mode and Analog Calibration tiles are gone.
- **Network category hidden on 1 GB devices.** Re-enable it from Home Categories if you need it.

### Media

- **Embedded MKV subtitles.** The video player finds SubRip and ASS/SSA tracks inside Matroska files and renders typeset ASS with positions, sizes and colours.
- **Chapter previews in Scene Search.** Chapters show real frame thumbnails, pre-cached when a video opens.
- **Global Shaders from the video player.** Pick Off, CRT, LCD3x, LCD, Blur Fill or a custom shader without leaving the video.
- **Large video files play reliably.** Seeking, chapter jumps and audio track switches on big MKV files no longer crash, freeze or desync.
- **Playlist management everywhere.** Add, remove and reorder tracks, videos and photos in playlists from any theme.
- **Menu sounds survive a headphone plug.** Sound effects keep working after you plug or unplug headphones.
- **Boot chime on the RG DS Plus speaker.** The chime and DSi ambience play from the first second of boot.
- **Volume overlay follows headphones.** The on-screen level tracks the real volume after a headset change, and volume keys no longer stall input.

### DraStic-nano (DS emulation)

- **GPU-accelerated hi-res 3D.** The DS 3D scene renders on the GPU with multisampling, DS-accurate blending, toon shading and stencil shadows, so hi-res 3D no longer costs CPU frames.
- **GPU 3D fixes and speed.** Mario Kart DS, Pokemon White 2 and GTA Chinatown Wars render correctly, and the 3D layer keeps 60 fps in heavy scenes.
- **Low-latency audio.** Game audio uses an exclusive low-latency stream, cutting output delay from roughly 300 ms to a few tens of milliseconds.
- **Wired headphones work in games.** Audio routes to the jack with a headset plugged in and back to the speaker path on unplug.
- **Clean, pop-free audio.** The clicks and pops in heavy scenes, after state loads and in steady play are gone.
- **Golden Sun Dark Dawn speech and capture-echo games.** Streamed speech no longer grinds, and games that build echo through the DS capture units (Yoshi's Island DS, Animal Crossing, Mario Kart DS and others) sound as they do on hardware.
- **Smoother frame pacing.** Heavy scenes pace to the panel's real refresh rate, ending the periodic micro stutter in titles like Pokemon White 2.
- **RG DS and RG DS Plus low-latency pipeline.** DS games on the dual-panel path present with less lag through a vblank-locked zero-copy flip path, a Low Latency toggle and a dedicated input thread.
- **Threaded 3D without extra lag.** Threaded 3D overlaps with CPU emulation so heavy scenes run faster with the same frames.
- **Fast-forward without corruption or flicker.** No garbage or black flicker in games that show their own screen captures, and no strobing after returning to normal speed.
- **Fast Forward Speed limit.** Cap fast-forward anywhere from 110 percent to 300 percent, or leave it Uncapped, with every frame rendered at the capped speed.
- **Fast-forward toggle and badge.** Fast-forward is a press-to-toggle with an amber badge, and input keeps responding while it is on.
- **Two FPS counters.** Separate BLIT and GAME counters show the present rate and the real emulation rate, on the dual-panel path too.
- **Run-Ahead (experimental).** An optional one-frame run-ahead, off by default, lets a press reach the screen up to two frames sooner.
- **38 RetroArch LCD and CRT shaders.** Faithful ports of RetroArch's handheld and CRT shaders that adapt to any screen size and never double their pattern under hi-res 3D.
- **Per-game settings override.** Create Per-Game Override snapshots every setting for the current ROM so later changes apply to that game only; delete it and the global settings return at once.
- **Undo Quick Save and Undo Quick Load.** A wrong hotkey press can be undone from the General page.
- **Quick Save and Quick Load on the landing page.** Slot 0 save and load sit on the General page.
- **Close Lid button and physical lid option.** A mappable Close Lid action toggles the DS hinge, and a quick physical lid close can pause and resume the game.
- **DraStic-nano no longer needs the DraStic APK.** Libraries, BIOS, firmware and default shaders ship in the system image, with saves in /sdcard/drastic-nano and an import offer on first launch.
- **DraStic Data Folder relocates your saves.** Move saves, states and shader overrides to any folder, SD card, removable media or network share.
- **Loading screen and zip ROM fix.** A progress screen shows while a zipped ROM extracts, and zipped ROMs no longer lose their save state.
- **DS Game Language.** Pick the DS console language from the General page.
- **RetroAchievements toast and badge toggles.** Turn the progress toast and challenge indicators on or off separately.
- **Cheat list paging.** L2 and R2 page through long cheat lists.
- **In-game menu without delays.** The overlay opens and navigates without stalls, toggles show their new value immediately, and long cheat names scroll.
- **Menu polish and full translations.** Power Off and Reboot ask for confirmation, every label is translated in all 14 languages, and controls bind to any pad button.
- **Quiet, faster exit.** Audio is muted the moment you exit, with no screech, and a back-hold exit takes about 2 seconds.
- **In-game brightness persists.** Brightness set in a game survives leaving it and rebooting, and works on the Brick.
- **Layout rows hidden on dual-panel devices.** Single-window layout rows are hidden on the RG DS and RG DS Plus, where each DS screen has its own panel.

### Gamepad and navigation

- **Faster list skipping.** L1 and R1 page in XMB, L2 and R2 jump to the ends, and the shoulder buttons jump by initial letter in DSi and Minima.
- **Trigger to axis while keeping the button.** GammaPad button-to-axis rules can send both the analog value and the original button.
- **Slide launch target picker.** The slide and rotate Launch target is chosen from an app and activity list, and a Close launched app action force-stops it.

### Network and Bluetooth

- **Syncthing built in.** The official Syncthing daemon ships as a background service you control from Network Shares in every home theme, Settings and TV Settings.
- **SD card paths stay stable.** A card ejected or remounted keeps the same volume id, so paths into it no longer break.
- **USB File Transfer switch works.** The USB Settings row actually switches between MTP and charge only.

### System and settings

- **Brightness remembered across boots.** The brightness you set is what the device boots to, with no flashes while the system comes up over the home.
- **Control Centre screen options (RG DS).** Double Tap to Wake and Screen Timeout for the bottom screen, from the Control Centre or GammaOS Toolbox.
- **First-boot setup on 1 GB devices.** Setup no longer runs out of memory, uses swap where needed, and retries failed app installs.
- **Faster first-boot setup.** Repacked app payloads and a data-driven setup script get a fresh device ready sooner.
- **MTP transfers stay alive.** A dedicated MTP screen holds the transfer in front and the MTP service can no longer be killed mid-transfer.
- **Apps get optimised on nano devices.** Installed apps are dexopted in the nano boot like on a full Android boot.
- **Silent intro dismiss before setup.** The NDS intro dismisses silently before the setup wizard instead of playing a cut-off sound.

### Full-Android and desktop mode

- **Auto-granted permissions in normal Android too.** Storage and microphone grants apply to frontends launched from a normal launcher, and stick after store updates.
- **Secondary-display home on Lite and Full.** The dual-screen secondary launcher ships on the Lite and Full images.
- **Sharper dual-stack apps on the RG DS and RG DS Plus.** Dual-screen apps render at the panels' native 1024x1536 instead of an upscaled 640x960.

### Fixed

- **Settings crashes in nano.** Network and Internet, Security, VPN, Wi-Fi Direct, credentials and Printing screens no longer crash.
- **30 Hz compositing on 61 Hz panels.** The framework follows the panel's real refresh rate.
- **Large libraries vanishing.** Big scraped and media libraries no longer lose their covers, names and playlists past an old size cap.
- **RG DS Plus home crash and starvation.** The home no longer aborts itself shortly after start on the 1 GB RG DS Plus.
- **Menu audio cutting in and out.** Navigation sounds no longer take all audio down on the RK3568 handhelds.
- **RetroArch and DraStic exits.** Holding Back returns to the home instead of restarting the app, and stock DraStic no longer launches on wake.
- **DraStic-nano cheats.** Cheats work again.
- **DraStic-nano stale exit request.** A leftover exit request no longer quits the next game on its first frame.
- **First-launch import keeps vendor defaults.** The one-time DraStic settings import no longer produces red panels on a factory-reset first launch.
- **Parked home returns upright.** The home no longer comes back from a DS session flipped on the RG DS Plus.
- **Touch in DS games.** Touch works after pressing the d-pad, and rotated panels get the home's touch calibration.
- **App crashes on AndroidKeyStore.** Apps using the Android keystore no longer crash in nano.
- **Video keeps playing after exit.** Leaving the video player in DSi or Minima stops the decoder and audio.
- **Control Center screenshot.** The Screenshot tile on the RG DS captures the game, not the Control Center.
- **Boot chime and Quick Resume.** Quick Resume boots no longer hang on force-SF devices, and normal boots chime.
- **Home wedged by a stale overlay flag.** The home recovers instead of hanging.
- **Silent audio after setup.** Menu sounds and music play after finishing the setup wizard on a fresh device.
- **Setup wizard on dual-screen devices.** The secondary panel is fully released during the wizard.
- **DSi theme polish.** Dark theme edge lines and scrollbar, the Gamma clock contrast, stale setting values and missing checkboxes are fixed, and Minima glyphs stay readable on light accents.
- **L1/R1 sound.** An XMB page-skip plays one cursor cue instead of a clipping burst.
- **Slide On Key Up and Down dialogs.** Ticked actions can be saved now that the dialogs have OK and Cancel.
- **Duplicate gamepad.** The hidden source controller no longer reappears next to the virtual pad after boot.

## v1.4.1 (August 2026)

A follow-up release that builds on the 1.4 foundation with a big round of theming, game-library and media additions, more DraStic-nano layout and save-state control, a faster and more reliable network and Bluetooth stack, a fuller desktop (normal Android) experience, and a set of important boot and compatibility fixes. Build lineage-21.0-20260806.

### Themes and the home look

- **DSi Dark Theme.** The DSi theme now has a dark variant. Turn it on in Theme Settings while the DSi theme is active and the whole DSi look (carousel, top screen, info page, dialogs, status bar and tile cards) flips to light text and icons on a dark field, live.
- **DSi accent colour support.** The DSi theme now follows the Colour setting. Your accent recolours the glossy list buttons, scrollbar, carousel selection frame, back button, scroll arrows and dialog borders.
- **Font scaling in every theme.** The Font Size setting now scales UI text live in XMB, DSi and Minima, and word-wrapped text reflows as you change it.
- **Theme Settings only shows what applies.** Rows that belong to a theme you are not using are hidden, so the menu stays short and relevant.
- **Show, hide and reorder home categories.** A new Home Categories editor in Theme Settings lets you hide columns you never use and reorder them. Drill into a category to hide individual rows too. Quick Menu stays first, Settings cannot be hidden, and at least one category must stay visible.
- **Distinct icons for Applications and Pinned Apps.** The Applications row now uses a grid icon and the new Pinned Apps row a push-pin, so they are easy to tell apart.
- **Heart icon for Favourites.** The Favourites row now uses a procedurally-drawn heart (glass on XMB, flat theme-tinted glyph elsewhere).
- **Larger, readable sort and pin banner.** The centred banner that confirms a game sort, folder view or pin now renders at a readable size with a solid backdrop in all three themes.
- **Clocks honour your Time and Date Format.** The DSi top-screen clock and the Minima status-pill clock now follow 12 or 24 hour Time Format, and the DSi date follows your Date Format.
- **Minima long names scroll by default.** Long game and app names keep their normal size and scroll on the focused row instead of shrinking. You can still pick Shrink to Fit in Theme Settings.
- **Minima wave opt-in.** The XMB Wave toggle now works in Minima as an alternative to the plain black canvas, and the choice persists across restarts.
- **Minima portrait scaling and button legends.** On portrait panels Minima scales by the short edge, and the A/B/Y glyph badges now size correctly at large font settings with letters that fit inside their rings.
- **XMB portrait scaling.** On small portrait panels XMB scales up so icons and text stay readable, the User Guide uses the full screen width, and the option side panel marquee-scrolls the focused row instead of truncating long labels.
- **DSi single-screen layout.** On single-screen 4:3 DSi layouts a top status bar reserves space for the clock, Wi-Fi, Bluetooth and date, the carousel scrollbar spans the whole panel edge to edge, and Game Information pages across L and R turns instead of overlapping.
- **Dual-screen settings and User Guide.** New DSi rows: Dual Screen (Auto, Top plus Bottom, Carousel-Only) and Screen Gap to tune the spacing between stacked screens on portrait panels. The DSi User Guide now spans both screens as a full-width paged reader.
- **Slide clock in DSi and Minima.** Closing an RG Rotate device now shows the PSP-style slide clock over a running game in DSi and Minima too, not just XMB, and in home or wallpaper mode it shows your wallpaper or the theme background instead of the XMB wave.

### Game library

- **Global Favourites.** Star any game with Add or Remove from Favorites in its Options menu. A single cross-system Favorites list appears under Game with your first star and disappears with your last.
- **Collections.** Group games from any system into named Collections that appear under Game. Create and manage them from a game's Options menu.
- **Rename or Edit Title.** Rename any game to override its filename. The new name shows everywhere (lists, Recently Played, search, Information) and is used as the scraper search query, so titles the scraper cannot match by filename can be renamed and then scraped.
- **Scraped title replaces the filename.** Once a game is scraped, its matched title shows in the Game category and search, and title-sort follows it. A manual rename still wins over the scraped title.
- **Set custom box art.** Pick any image from your Photos as a game's cover with Set Boxart. It appears immediately in every theme. Reset Boxart removes it.
- **Scrape one game with a custom name.** Scrape with Custom Name re-scrapes just that game using a name you type, without renaming the file.
- **Game sort (Y).** Press Y in the Game category to cycle the system tile order: Default, A to Z, Most Games, By Manufacturer. It persists and never reorders your actual collection.
- **Multi-disc .m3u grouping.** Multi-disc games referenced by a .m3u playlist now group into one launchable entry instead of listing every disc. On by default.
- **Subfolder launch fix and optional recursive scan.** Games in subfolders launch correctly with standalone emulators, and you can turn on Scan ROM Subfolders (Settings, GammaOS Toolbox) to scan up to six levels deep. One level by default.
- **Bulk auto-add systems (ES-DE style).** Auto-add Systems from Folder imports every recognised system from a ROMs root in one pass, linking to built-ins or creating new systems and skipping empty or media folders.
- **Missing-emulator warning.** If a game's core or app is not installed, Nano shows a toast instead of black-screening.
- **Manage Game System shortcut.** Press Options on a system row under Game and choose Manage Game System to jump straight to its editor.
- **See where default ROM folders live.** The Scan Folders screen now lists the built-in default folders (like ROMs/nes/) with their game counts, and removing a scan-source folder shows a Cancel or Remove Folder confirmation with the folder path.

### Apps and home

- **Pin apps to the home.** Press Y on any app to pin it. A new Pinned Apps row appears in the Game column with your apps' real icons, kept across restarts.
- **Show All Apps and Refresh.** The Applications Options menu adds Show All Apps (include system utilities) and Refresh Applications List (rescan now). Newly installed or uninstalled apps update immediately.
- **Store-installed apps and RetroArch listed.** Apps installed from Google Play, F-Droid or Aurora now show in the default Applications list, and RetroArch appears there so you can open its UI directly.
- **Keep Running in Background.** An app's Options menu has a Keep Running in Background toggle so tools like music players or file managers are not force-stopped when you exit.
- **Files app with controller navigation.** The standard Files (DocumentsUI) app is in Applications and is fully d-pad navigable; it focuses the first item on load and keeps focus on-screen.
- **GammaBrowser bundled.** A web browser now ships in all Nano builds, not just TV builds.

### Media

- **Portrait music player.** On tall portrait panels the Now-Playing view switches to a vertical phone-style layout: a large centred album jacket, title and artist below, a full-width seek bar and controls under it.
- **Touch seek bar and wallpaper scrim.** Tap or drag the seek bar to jump (local tracks), with a preview while dragging that commits on release, and a dark scrim keeps the art, text and controls readable over a busy custom wallpaper.
- **Delete a track without leaving the player.** Deleting the current track now keeps the music player open and moves to the next track instead of dropping you to the home menu.
- **Folder view for Photos, Videos and Music.** Press Y to cycle sort modes; the final mode groups each library by parent folder. Persisted per library.
- **Real bulk photo delete.** Deleting a photo group (by folder, month or year) or several checked photos now permanently removes the files. Bulk photo copy was removed because the clipboard holds one path; single-photo copy still works.
- **Video custom icon.** In the video player, press Options then Change Icon to grab the current frame as that video's column thumbnail.
- **Video wallpaper hover preview.** When choosing a video wallpaper, the focused clip plays a live preview in its grid cell before you pick it.
- **Adjustable wallpaper dimming.** A Wallpaper Dimming setting (0 to 70 percent, default 25 percent) adds a scrim over photo and video wallpapers so bright images do not wash out the icons and text.

### DraStic-nano (DS emulation)

- **General overlay page.** The in-game overlay now opens to a General tab by default, gathering everyday actions: Brightness, Performance, Restart Game, Exit Game, Power Off and Reboot.
- **Adjustable screen layout.** New Layout X Offset, Layout Y Offset and Layout Scale rows in the Video section nudge and zoom the screen display, with Reset Layout Tuning to snap back.
- **Two vertical layout presets.** Big Top plus Small stacks the two screens directly (768x576 and 512x384, with a Swap toggle). Big Top plus Tiny is a dynamic preset that fits the big screen to full width at the top and gives the rest of the height to the tiny screen at the bottom.
- **On-screen FPS counter.** Toggle an optional FPS counter in the Video overlay; it shows the present rate over a rolling one-second window, top-right, sized to stay readable at any resolution.
- **SF render options (opt-in, off by default).** For fill-bound panels: Half Resolution renders at half size and nearest-upscales to quarter the fill cost; 16-Bit Layout uses RGB565 to halve bandwidth; SF Vsync Lock phase-locks the present loop to the panel vblank.
- **Save State and Load State bindable actions.** Quick-save and quick-load (slot 0) can be bound to any button and work even with the overlay closed. L3 and R3 are now freely rebindable, and binding a key clears it from any other action to avoid conflicts.
- **Firmware language honoured.** DS games now boot with the firmware language (and system name, birthday, colour) from DraStic's own settings instead of always defaulting to English.
- **Custom DraStic data folder.** Point DraStic-nano at a shared-storage folder from Settings, Game Settings, DraStic Data Folder so saves, config and BIOS live in one place you can reach outside the app.
- **Guide strip fits small panels.** The in-game guide strip (L and R tabs, hints) now shrinks and centres to fit narrow panels like the Brick instead of clipping.

### Gamepad and navigation

- **DSi and Minima page-skip and hold-to-accelerate.** L1 and R1 page-skip through blocks of items in DSi and Minima game lists, and holding a direction now accelerates the scroll like XMB (the carousel keeps its DSi cadence).
- **Wrap-around navigation.** DSi and Minima lists wrap from the last item back to the first.
- **DPAD and Analog Swap action.** GammaPad gains a custom button-action that swaps the d-pad and analog stick.

### Network and Bluetooth

- **More responsive Wi-Fi and Bluetooth state.** A resident system bridge pushes live Wi-Fi and Bluetooth status to the HUD and reads the settings-screen lists from framework data instead of parsing shell output, so indicators and lists are accurate and fast.
- **Reliable Bluetooth discovery and pairing.** Device scanning uses native discovery so nearby devices appear reliably. Already-paired devices can be re-registered, pairing codes are shown clearly, and pairing, connecting and scanning now have real timeouts (Bluetooth pairing up to 80 seconds).
- **Setup wizard fixes.** The setup wizard no longer blanks out after idle time, renders in the Minima theme, and shows a clear prompt to turn Wi-Fi on when you scan with the radio off.
- **Change password, Forget, and tricky SSIDs.** Changing a saved network's password works directly, Forget properly removes a network, networks with spaces in the name connect, and the password shows in the clear as you type it.
- **Bluetooth toggle in System Settings.** The Bluetooth and Accessories screen now shows the on or off toggle even when Bluetooth is off.

### System and settings

- **USB File Transfer (MTP).** Switch the USB connection to File Transfer (MTP) or Charge Only from Settings, USB and Docking, so you can move files to a PC without ADB.
- **OSK paste with Y.** Press Y on the on-screen keyboard to paste from the system clipboard, handy for long URLs.
- **RGB fixes.** Effect then Off now really turns the LEDs off, solid colours display vividly at full brightness, there is a full-screen d-pad HSV colour picker with a live hex readout, and a Navigation Sounds toggle silences UI sounds while keeping the boot jingle.
- **Auto-granted storage and mic permissions.** Apps that declare storage and microphone permissions are granted automatically (still revocable in Settings), and permission dialogs are now controller-navigable.
- **Widevine L3 compatibility.** A Widevine L3 Compatibility toggle in GammaOS Toolbox fixes streaming apps (such as the Disney+ error) on uncertified devices.

### Full-Android and desktop mode

These apply when you boot into normal Android (desktop or TV) mode rather than Nano.

- **Custom notification shade (TvGammaShade).** A shade with paged Quick Settings tiles, brightness and volume sliders, live notifications and swipe-up-to-dismiss. Toggle it with the ALL_APPS key. On split-brightness devices it shows a slider per panel.
- **Full Android Settings app.** The desktop build now ships the complete Settings app instead of the cut-down TvSettings, and the Settings dashboard includes GammaOS Toolbox plus shortcuts to the hardware control apps.
- **Screen orientation in normal Android.** A GammaOS, Screen Orientation screen (Auto, Landscape, Portrait plus clamping) persists between Nano and normal Android, and the RG Rotate hardware slider is respected in normal Android too.
- **Dual-screen home and per-app primary screen.** Desktop mode keeps a launcher on both displays, and dual-screen apps (like Cocoon Shell) can be set to Run on Primary Screen with an auto-detect prompt; the Control Center yields the bottom panel to them.
- **Per-display volume.** Volume can be set per physical display, with per-display sliders in the shade.

### Fixed

- **Full-Android boot hang fixed.** Restored FallbackHome's HOME intent-filter so booting into normal Android no longer hangs.
- **Deltarune and GameMaker activity-chaining fixed.** A self-relaunching app is now kept in front instead of raising the Nano overlay, so games like Deltarune that chain activities keep running.
- **Per-display volume crash fixed.** Adjusting per-display volume on a secondary screen no longer crashes SystemUI.
- **Large-ROM stability.** A whole-device freeze on large DS ROMs is fixed (the ROM is no longer pinned in memory), the DraStic Quick Resume boot-loop on large ROMs is resolved, and large ROM cache copies are throttled and skipped when already staged.
- **DraStic-nano input and sleep.** The double overlay and lost input around DS games is fixed, the in-game overlay no longer leaks the input grab after a Quick Resume, controller input is restored for an app launched via the overlay after DraStic-nano, and the DS core pauses when the device sleeps on the SF path.
- **RG Rotate square panel.** Apps on the square panel are forced to landscape so they render across the whole screen instead of half of it.
- **Minima and DSi polish.** The Minima button-legend circles and list spacing are fixed at large font sizes, non-focused XMB list labels are clipped so they never overlap the value, and DSi touch mapping is corrected in the stacked dual-screen layout.
- **Setup and compatibility.** SearchManagerService and SliceManagerService are started in minimal boot so SearchView and slice-backed apps do not crash, the Daijisho home activity resolves dynamically, first-run setup errors are quieted, and the removed status_bar_brightness_control setting is dropped from first-boot setup.
- **Google apps.** The arm64 GmsCore and Phonesky seeds were refreshed to cut first-boot updates, then moved to the uncompressed-dex builds with the presigned-apk dex check skipped so they install and run reliably.

---

## v1.4 (July 2026)

The biggest GammaOS release yet. This cycle is built around a from-scratch, frame-accurate recreation of the PlayStation 3 XMB inside GammaOS Nano, a complete set of built-in media players (music, video and photos) and a controller-first web browser that need no separate app, system-wide Network Shares that make a NAS look and behave like local storage, the DraStic-nano Nintendo DS player with RetroAchievements and Quick Resume, the RG DS dual-screen Control Center, custom wallpapers everywhere, and the PSP Go slide clock. Underneath it all is a heavy push on boot speed, memory footprint, sleep and wake reliability, orientation handling and cross-device support.

Naming note: the lean, low-RAM edition that was tagged "Core" during development is now branded GammaOS Nano, and the built-in DS player is DraStic-nano. Everything below is grouped into three areas: GammaOS Nano (the boot-to-play experience and the Nano edition), DraStic-nano (the built-in DS player), and GammaOS Next (the shared platform that every build is based on).

<details>
<summary>GammaOS Nano - the boot-to-play experience</summary>

GammaOS Nano is the boot-to-play experience: a from-scratch native launcher that grabs the panel at power-on and paints a full PlayStation 3 XrossMediaBar recreation, with built-in music, video and photo players, a controller-first web browser, networking wizards and a settings tree, plus a lean low-RAM "Nano edition" build for 1GB devices.

### Key features

- **PS3 XMB home menu** - A 1:1 recreation of the PlayStation 3 XrossMediaBar as the Nano launcher: the authentic horizontal category rail with vertical item lists at firmware geometry, populated from the real XMB data tree (every Settings, Photo, Music, Video, Game and Network item, submenu, icon and description) with emulator consoles, Recently Played and Applications under Game. Launching a ROM or app creates a Recently Played entry and the list reloads from disk on every return so recently launched titles surface and refresh automatically. It uses the firmware animation language (250ms category slide plus crossfade, easeOutBack item scroll, timed submenu collapse) and the authentic PS3 Rodin font.
- **PS3 XMB animated wave wallpaper** - The real PS3 wave background ported from captured cloth geometry and a keyframe sequence with Catmull-Rom interpolation and the silk shader over a per-month day/night gradient, holding a locked 60fps. A responsive virtual 1920x1080 layout model adapts to 4:3, 1:1, 3:2, 16:9, 21:9, portrait and arbitrary resolutions without stretching.
- **Glass XMB icons with live-wave refraction** - Category, sub-item, console and RetroArch icons drawn with per-icon normal-map relighting (two Blinn-Phong lights), live-wave chromatic refraction, silver matcap, dual specular lobes, fresnel rim and fresnel-driven translucency in a premultiplied HDR composite, with alpha-silhouette bevels for icons without a normal map, plus real per-game console icons and full-colour app icons. Applications gets its own dedicated app-grid icon so replacing the game cartridge art no longer spreads to every console game.
- **PS3 XMB analog clock, status bar and particle field** - A right-anchored clock with a rounded-corner U-frame, group drop shadow, three-pass analog face (shadow, glow halo, crisp) and DD/M H:MM time, a status cluster showing real battery percentage plus Wi-Fi and Bluetooth glyphs, and a firmware-extracted glitter particle field (1400 particles with damped Brownian glide, sharp specular twinkle, depth-of-field defocus and gold/silver/white edge reflections) projected through the exact firmware matrix on any aspect and orientation.
- **PS3 XMB cold-boot intro** - The cold-boot sequence plays the wave and gradient rising from black, the logo and footer with a left-to-right wipe, a liability notice over a live blurred backdrop and a staged icon and label pop-in into the XMB, on a normal cold boot only.
- **Theme Settings, settings dialogs and side-panel choosers** - Fully functional Theme (Theme, Colour, Background, Font, Day/Night with forced time-of-day lighting and HSV hue-rotated colour), a 1:1 port of the PS3 fullscreen settings dialog pages (System Update, System Information, Date and Time, Network and more with vector illustrations), and web-accurate side-panel choosers with a slider control, all over a live-blur backdrop.
- **Built-in music player** - A self-contained NanoAudio engine decodes mp3/flac/m4a/aac/ogg/opus/wav through AAudio with a 512-point FFT visualizer, a real music library with folder import and tag reading, album and playlist browsing, a full-screen PS3 Now Playing screen with a 14-button control panel and transport, album art (including embedded ID3 covers), real track metadata and Information, M3U/M3U8 playlists, and background and screen-off playback that keeps going with the panel dark through sleep.
- **Music visualizers** - The Now Playing screen carries multiple 1:1 XMB visualizers: XMB Waves (the home background morphs into the PS3 music field and back), a Canyon terrain flythrough with all 57 real presets, a ray-marched Globe with five firmware camera scenes, and the procedural wallpaper shaders (Plasma, Fire, Aurora, Ripple, Checkerboard, Spiral, ribbon), all bass-reactive at a locked 60fps.
- **Built-in video player** - A NanoVideo hardware decode engine (AMediaCodec into a GL external texture, PTS-paced) with a video library, full-screen player and a 24-cell control panel: A/V-synced audio, multiple audio tracks, subtitles (SRT/VTT sidecars, mov_text/tx3g and DVB bitmap), CEA-608 captions, Scene Search chapters, resume-from-position, buffering spinner, brightness on Up/Down, and playback of AC-3 (via vendored liba52), scrambled HDHomeRun/ATSC .ts, AVI (Xvid/DivX) and anamorphic broadcast.
- **IPTV and Internet Radio** - Live IPTV channels in the Video section (Free-TV playlist or a custom m3u URL, browsed by group and channel over HLS) and Internet Radio in the Music section (community station lists with the full Now Playing screen, visualizers and background playback, decoding Ogg/FLAC/HE-AAC streams), both with a cancelable loading spinner and appearing in global search.
- **Built-in photo viewer** - The XMB Photo section with a recursive library scanner, folder import, By Month/Year/Album grouping, a scrolling thumbnail grid with a disk cache, and a full-screen viewer (fit/rotate/zoom/pan, Normal/Slide/Fade effects, EXIF overlay, slideshow, Set as Wallpaper, Trimming crop, copy/print and multi-select), decoding 12-16MP photos scaled on decode at 60fps.
- **GammaBrowser controller-first web browser** - A lightweight dark WebView browser (com.gammaos.browser) built for a gamepad: focusable back/forward/reload, an address bar, load progress, bookmarks and history, a desktop-site toggle, a d-pad/stick mouse mode with accelerating cursor, a controller-first on-screen keyboard hosted over the page, and a configurable default search engine.
- **PS3 XMB in-game overlay** - A resident overlay raises the XMB over a running app on a power hold, dimming it behind a scrim while it keeps running, with an overlay-home launcher that comes up as the full wallpaper XMB when an app exits and launches apps and games itself, cleanly saving state out of RetroArch and DraStic. The overlay wave is optimized to near-60fps on tile GPUs with universal Android performance hints.
- **XMB Quick Menu and Quick Settings** - A Quick Menu category with Screen Brightness, Performance Mode, Close/Kill app actions and a Power submenu (Restart, Power Off, Recovery, Safe Mode, and Boot Android which reboots out of Nano into full Android), a Quick Settings submenu surfacing the full GammaOS QS tile set plus stock toggles (Wi-Fi, Bluetooth, Airplane Mode, Location, Do Not Disturb, Auto-Rotate), a Global Shaders menu driving the system-wide shader, and a Notifications submenu.
- **Hierarchical settings tree** - A full d-pad and ABXY navigable settings tree mirroring Android Settings plus the entire GammaOS Toolbox (Network, Connected Devices, Display, Sound, Battery, a GammaOS group of 19 subcategories, System and About), with settings bound to real Android values, a native Gamepad settings screen (tester, calibration wizard, remap and combo editors), GammaRGB and GammaEQ submenus, a File Explorer with copy/move/rename/delete, and User-configurable Game Systems (118-platform emulator picker, 849-icon set).
- **Boxart scraper** - A ScreenScraper.fr and TheGamesDB scraper with per-system overrides, replacing generic ROM icons with downloaded covers, fading scraped fanart in as a hover background, and a rich game Information page with scraped metadata (genre, players, rating, release date, developer, publisher and description).
- **Native first-boot setup wizard** - A localized setup wizard that runs before the XMB on a fresh device: an iOS-style animated multi-language welcome greeting, then Language, Wi-Fi, Bluetooth, Timezone (with a raymarched 3D Earth globe), a system-configuration step and Finish, all in the PS3 dialog visual language over the XMB wallpaper.
- **PS3 network and Bluetooth wizards** - The full PS3 NETCONF Internet Connection wizard (Easy/Custom, wired/wireless, WLAN scan, security and key entry, static IP/DNS/MTU/proxy/PPPoE applied for real via WifiManager) and a PS3 Accessory Settings Bluetooth flow (inquiry scan, PIN and passkey pairing, connect/disconnect/delete, discoverable and inbound requests, radio on/off), plus a functional Date and Time screen with a real NTP sync, and a Network Shares screen managing SMB/NFS/WebDAV/FTP shares.
- **Multi-script on-screen keyboard** - A full reimplementation of the Leanback TV keyboard behind a frosted-glass panel, extended to 16 responsive Latin layouts with accent popups, Korean Hangul, Chinese Pinyin with a Hanzi candidate bar, Japanese romaji-to-hiragana with kana-to-kanji conversion, plus Cyrillic, Greek, Thai and right-to-left Hebrew and Arabic with contextual shaping, driven by controller and finger touch.
- **PSP Go slide clock** - A 1:1 port of the web XMB PSP Go slide clock summoned by the swivel/slide sensor: a refractive glass disc sampling the live wave, app or wallpaper with gyro parallax, a traced analog face with a spring-snap second hand and comet trail, an entrance explosion of 32 PlayStation glyphs and tumbling icons, an XMB blow-away transition with a wave surge, and a live 60fps SurfaceFlinger-mirror backdrop, drag-to-dismiss and a Slide Behaviour settings screen.
- **DSi System Menu home theme** - A 1:1 Nintendo DSi home theme for the RG DS dual panels: a dual-screen carousel and top screen, the glossy blue selection frame, System Settings styling, DSi dialogs and wizards on the bottom touch panel, touch scrub with momentum fling, the boot cascade and launch tile-lift, with assets baked into the system image so the theme survives a factory reset.
- **RG DS bottom-screen Control Center** - While a single-screen app runs fullscreen on the top panel, the bottom panel becomes a live dashboard: CPU/GPU/PWR/RAM ring gauges, SoC/GPU temps, a status bar, an analog PSP clock, draggable volume and dual-brightness sliders and an 8-tile quick-settings grid, plus a second app-launcher page that launches apps on the bottom panel, dual-screen controller focus with tap-to-switch, and a Close App tile, with idle dim-to-off and tap-to-wake.
- **Custom wallpapers** - Still-image wallpapers behind the XMB and DSi homes picked from the Photos album grid, a looping video wallpaper on the primary screen (yielding the shared hardware decoder to the player and apps on demand), separate per-screen wallpapers on the RG DS, and an XMB Wave on/off toggle, with every frosted backdrop, glass icon and the PSP clock sampling the chosen wallpaper.
- **Global search and universal media scan** - Select on the home XMB opens a categorized search across Games, Music, Photos and Videos, and the media scanners always index the standard DCIM/Pictures/Movies/Music folders on internal storage and every mounted SD or USB volume in addition to imported folders.
- **Bluetooth media transport controls** - A NanoMediaBridge service owns a MediaSession and bridges AVRCP play/pause/skip from a headphone or car head unit to the native player and mirrors now-playing metadata back to the head unit display, with radio and IPTV next/prev stepping the station or channel.
- **Nano edition low-RAM build** - A lean build for 1GB devices that reaches setup in around 106s with zero OOM kills: keyguard and the phone Settings app removed, TvSystemUI adopted with an ATV volume slider, LMK and boot-timeout tuning, a lazy on-demand 32-bit zygote, faster PMS scanning in minimal boot, a matching dex2oat boot image, a NanoBtStable A2DP stability monitor tied to the Nano screen-off/powersave path, and aggressive RAM reclaim that frees the overlay and menu working sets while a game is foreground.
- **DRM-direct boot rendering** - The whole home renders by grabbing DRM master and painting the panel through a headless EGL context independent of SurfaceFlinger (with connector-mode and atomic-modeset fallbacks and a SurfaceFlinger fallback where the driver needs it), across Qualcomm SDE, Rockchip, MediaTek, Allwinner and Unisoc/Spreadtrum SoCs, with an early-boot audio engine that sounds the boot chime before audioserver is up.

### Enhancements

- Removed the Android boot animation from the Nano boot path (file-first skip decision that also preserves the Boot Android menu action), bringing first paint forward by roughly 14 seconds, with deferred DraStic preload and a matching uffd/CMC boot image shaving further seconds off cold boot.
- Boot-time and OOM tuning on 1GB ATV reaches the setup wizard in around 106s with zero OOM kills, and a 16s per-boot dex2oat boot.art regeneration is eliminated by matching the runtime read-barrier path.
- Faster PMS scanning in minimal boot trusts the package cache without stat-checking each APK and skips parsing 38 unused system packages.
- 15-language localization for the entire Nano UI (XMB, wizards, dialogs, keyboard and DraStic-nano overlay) via a resource-file translation layer with English fallback and a System Language picker, with CJK and Arabic fonts added to the fallback chain.
- Extensive XMB rendering polish: per-size glyph rasterization for crisp text at any scale, a user UI-size zoom, orientation-derived text outlines, eased category slide and player cross-fades, web-accurate submenu collapse with depth-of-field blur, an analog-hand spin on context change, anti-aliased content icons, readable subtitles with word wrap, and a rebuilt web-accurate side picker.
- Deep XMB performance work holds 60fps and cuts settled cost: an adaptive idle frame-rate that drops to 30fps and snaps back on input, the wave interpolated on the GPU instead of the CPU (freeing 21MB), batched clock and geometry draws, uploaded-once uniforms, near-60fps overlay wave on tile GPUs, and universal Android performance hints (setFrameRate, ADPF, IPower).
- Real System Information and System Name data, data-driven binding of XMB settings leaves to real Android settings, boolean 0/1 chooser matching, context-appropriate framework-vector glass menu icons, and an XMB Settings tree cleanup that hides irrelevant PS3-firmware rows.
- GammaOS debranding: a GammaOS-branded boot logo and wordmark, a faded liability notice replacing the epilepsy warning, and remaining PS3/Sony/PlayStation mentions renamed across menus and all 14 locale files.
- Themeable button prompts (letters or PlayStation vector glyphs, A/Cross or B/Circle OK) with anti-aliased procedural glyphs, and Quick Settings that mirrors the Android SystemUI tile order and blacklist.
- One universal volume across every audio stream with a unified volume and brightness slider HUD shared by the home and in-game overlay, SELECT-plus-volume brightness gated to a genuinely held combo, and volume keys working in the overlay.
- Music and video refinements: now-playing glow and resume-on-enter in the Music column, clock-bar now-playing note, Now Playing control-panel polish, video player 1:1 audit fixes, AAudio stream reopen on a headphone route change, and a single-connection live HLS demux locking A/V on IPTV.
- Finger touch across the XMB, dialogs, keyboard and all three media players (swipe-to-navigate, momentum scroll, pinch-zoom, drag-to-scrub), and touchscreen taps driving the Leanback keyboard.
- Foreground-aware screen orientation with a global force-orientation mode, portrait-native mode for portrait handhelds, an upright overlay in forced portrait, rotation-aware touch, and correct rendering on rotated-plus-flipped DRM panels.
- Applications list live-refreshes on install and remove with real icons and a cursor glide to the new app, plus Uninstall and an interactive App Information page (permissions, clear cache and data, storage) served by system_server.
- GammaBrowser refinements: OSK as the only keyboard with live typing, an accelerating mouse cursor, edge-scroll that works on inner scrollers, WebView memory cuts, address-bar search using the XMB-selected engine, tap-the-address-bar to raise the keyboard, and a Default Browser setting to open pages in any installed browser.
- TvSettings and power-menu enhancements for the Nano edition and ATV: the GammaOS Toolbox and battery settings ported in, a BT rename, screen-timeout, brightness and colour entries, a native Gamepad settings screen, and Controller Options plus brightness and performance in the power menu on all ATV builds.
- Real drawn checkboxes on multi-select settings rows, discoverable Remove Folder options, a Rescan Games action, per-app Dual-Stack allowlist toggles, and a Slide Behaviour settings group configuring the swivel sensor with multi-select actions and a sleep delay.
- Early-boot Nano audio across SoCs: a boot chime and nav SFX through tinyalsa or the vendor HAL before audioserver, PS3 nav sounds, a direct-ALSA mixer for looping DSi BGM, and per-SoC output-path bring-up (ES8388, MediaTek AW87xxx, Unisoc AGDSP).
- Screen-off behaviour respects the timeout on non-input-grabbing TV homes while keeping the display awake during navigation, apps and video playback, with music continuing audio-only screen-off.
- Nano bring-up on Unisoc/Spreadtrum boards (force-SF home, early chime, YUV_420_888 video path) and reliable DRM-home wake from deep suspend with a wakelock and epoll wakeup.
- Aggressive RAM reclaim for 1GB devices: the DRM home and overlay are never resident together, the parked overlay munlocks its working set for the foreground game, and menu GPU and CPU memory is right-sized with park-time GL frees.

### Bug fixes

- SurfaceFlinger fallback when DRM-direct EGL setup fails (EX8 MediaTek), Qualcomm SDE backlight preserved in a normal Android boot, and brightness kept in sync between Nano and Android.
- Controller input device re-created reliably at boot after the apex uevent flood dropped its add event, so the gamepad works in the menu.
- Quick Resume restored and improved after boot-speed regressions: the libretro preview no longer paints black, DraStic and RetroArch hand off seamlessly (holding the desaturated preview until the game draws), previews resolve the warm staged cache instead of polling late-mounting FUSE, on force-SF panels the preview itself is composited through SurfaceFlinger, and the RZIP save-state parser matches the real container format.
- Game launches deferred until the system is ready (boot completed, storage mounted) with a busy toast and queued press, and a launch refuses a missing ROM with a clear message instead of handing a dead path to the emulator.
- WebView Chromium sandbox spawn fixed on zygote64-only ATV builds so SmartTube and other WebView apps play video, APK install works in minimal boot, and AppWidget, DevicePolicy and Trust services start so apps do not get null managers.
- PS3 XMB restored to 60fps (missing from the frame-budget condition), cheaper cached backdrop and OSK blur, the battery glyph polling correctly, gateway/DNS read from LinkProperties, and the photosensitivity/liability warning showing the blurred wallpaper instead of black.
- Setup wizard input fixes: the network step opens the wizard instead of launching RetroArch, Back closes the keyboard first, chained-field and submit-callback bugs resolved, numeric date/time auto-format with per-field validation, an Enter action key, and PS3-style language, timezone and configuration screens.
- Date and Time correctness: Set via Internet fetches real time via a curl Date header, and the Daylight Saving toggle actually shifts the clock via a fixed-offset zone.
- Extensive video and audio playback correctness: upside-down video fixed, decoder teardown made asynchronous so it never trips the render watchdog, HW decoder recovery and cold-start windows, A/V preroll start-gate so audio and video begin together, drift fixes so the picture never runs ahead of audio, PCR-bisection seek for VBR MPEG-2 .ts, feeder-thread audio for recorded .ts, AAC with a bogus sample rate, and shutdown never hanging on a wedged decoder.
- Overlay correctness: gated to nano mode only so the stock power menu works in normal Android, real PowerManager sleep for the DRM home, the power button restored on the post-game overlay, clean game-switch exit with a force-stop fallback, single-instance handover with a zero-CPU park, entrance animation on first load, input isolation held across orientation changes, and rotation-aware touch and rendering.
- Music and video watchdog and threading fixes: the render watchdog no longer kills a parked or sleeping nano process, ROM and library rescans pause while a player is on screen, blocking metadata and file writes moved off the render thread, the play-queue kept valid across a library reload, and NanoTsDemux per-title state reset so a second .ts plays correctly.
- Stop forcing stock CPU clocks on boot and never force a performance governor, follow-screen joystick LEDs sampling the DRM framebuffer, saturated GammaRGB LED swatches, restored haptics on the TV target, and the USAP process pool disabled to reclaim ~25MB.
- Gamepad and toolbox toggles fixed to store 0/1 instead of true/false (so Controller Enable, Merge, Hide Source, PWM and others actually engage) with a config_version bump for a live daemon reload.
- Ported gamepad settings made fully controller-first: native remap, device, blacklist, combo-map and axis-to-button pickers replacing OSK-text editing.
- RG DS dual-screen fixes: the bottom panel boots at native size with dual-stack resolution taken on demand, the Control Center no longer squishes and keeps the controller reaching the top app, the in-game overlay covers both screens over a dual-stack app, the nano OSK renders on the bottom touch panel, the bottom keyboard no longer flickers or garbles the backdrop over the PSP clock, the Control Center hides while the soft keyboard is up so the IME shows on the bottom, and Quick Resume shows the resume splash on both panels held until the ROM is readable.
- Power-button sleep no longer panics the RG DS kernel (never reading the read-only bluesleep node), the home resumes when an app finishes its own activity without dying, and held-modifier flags clear on emulator exit and rotate keys.
- RG Rotate fixes: seamless rotation with SurfaceFlinger pinned at rotation 0, aligned touch and launch handoff, a full-viewport force-SF render, and correct overlay and visualizer rotation.
- Mali Bifrost wave-FBO crash fixed (scudo secondary-cache purge before mlockall) with a single-stepped wave on dual displays, the DRM volume indicator suppressed so it never blanks the panel, and the overlay process no longer clobbering drm_active.
- Hall-effect lid sleep and wake for the home XMB and DraStic-nano with a stabilized DRM suspend, the render loop paused while the screen is off, and wave keyframes freed only when they are the frozen refraction source.
- IPTV robustness: a failed channel no longer freezes the device, a live stream runs for hours by hole-punching its on-disk cache, and video and stream opens run asynchronously with a cancelable spinner so the menu never freezes.
- Network share fixes: album-art probing, folder listing, photo-cover and wallpaper decodes moved off the render thread for NAS-hosted media (with a Loading placeholder row shown while share-hosted listings and file-browser entries resolve on a worker) so a slow or sleeping share cannot trip the watchdog, and a share is listed once instead of twice.
- Play H.264/HEVC .ts via the system extractor, anamorphic aspect ratio corrected, wave_seq2.bin validated against a boot-time heap overread, and the setup wizard skipped once provisioning is persisted.
- PSP clock correctness: summons on the first swivel over an app, the SurfaceFlinger-composited home no longer freezes on a summon, over-app icons and surround no longer flicker, date text sized correctly with an anti-aliased face, the running app rotates correctly under the scrim, and edge-numeral glow clipping and upside-down over-app content fixed.

</details>

<details>
<summary>DraStic-nano - the built-in Nintendo DS player</summary>

DraStic-nano is a from-scratch, in-process Nintendo DS runner built directly into GammaOS Nano, driving libdrastic inside the nano companion and rendering both DS screens itself, so it runs more efficiently on the RG DS than stock DraStic and unlocks features stock DraStic never had, headlined by RetroAchievements support and Quick Resume.

### Key features

- **In-process DS player with DRM and SurfaceFlinger backends.** Runs DraStic in-process as a GammaOS Nano companion and renders both DS screens through a pluggable display-backend seam. A DRM-direct backend (master-grab retry, broken-vblank detection with page-flip pacing) and a SurfaceFlinger backend (a thin host activity hands its SurfaceView to the drastic-nano process, with a loading splash until the first frame) are selected automatically. DS ROMs launch into DraStic-nano with a fade-to-black transition and get a Recently Played entry.
- **RetroAchievements (cheevos) support.** Full RetroAchievements integration in the built-in DS player via rcheevos rc_client: log in with a stored token or a password fallback and a chained on-screen keyboard, canonical DS-hash game identification, leaderboards, rich presence, offline unlock queueing, and on-disk badge and set caching. Because DraStic-nano runs in-process, the achievement client reads emulated DS Main RAM directly with no IPC, which is the technical basis for running cheevos efficiently on an in-process emulator. The in-game Achievements overlay shows your account, a live Hardcore toggle, the achievement list (unlocked in gold, locked and grouped by progress), a queued unlock, completion and message banner, challenge indicators and measured-progress popups, with rich-presence and leaderboard strings using the same per-glyph non-Latin font fallback as the rest of the overlay. On dual-screen devices the bottom screen becomes a detail and touch-driven online-leaderboard panel. Hardcore mode enforces the official integration-guide restrictions (no save-state load, no gameplay-altering cheats, no fast forward and no launch auto-resume while hardcore) and always boots the game fresh. It also resolves DraStic's 16KB ARM9 Data TCM (D-TCM) so achievement sets that read that region are supported rather than marked unsupported. The RetroAchievements service is granted the inet group so its HTTP worker can reach the network.
- **Quick Resume for the DS player.** Save-and-exit reaches the in-process binary, Quick Resume surfaces in the Quick Menu, a live game preview shows in the boot splash with a graceful reboot handover, and resume primes when launching from the overlay home. Save-state auto-resume matches the drastic-android-mod behaviour: it boot-loads slot 9 when auto-load is on and writes the slot-9 autosave on a graceful exit.
- **In-game cheats page.** A Cheats section in the in-game overlay drives DraStic's cheat engine: browse the preloaded list for the running ROM, toggle cheats with multi-select folders, add custom Action Replay codes, search and filter, turn all on or off, and persist choices across reloads. Text entry uses a faithful port of the XMB on-screen keyboard (real Leanback key tables, glyph keys, a SYM page and a Search button) shown on the bottom DS screen with a scrim and driven by d-pad or direct touch.
- **Picture-in-picture inset.** An overlapping picture-in-picture inset can sit in any corner (bottom-right, bottom-left, top-right, top-left; default bottom-right), set via the PiP Corner option in the in-game Video menu alongside Layout Preset and PiP Opacity.
- **Fast-forward with frame blending.** Hold R2 to fast-forward with a capped, tunable speed multiplier. An FF-only cross-fade snapshots the previous frame and blends it in the screen-draw shader so the frameskip strobe becomes fluid motion-blur (byte-identical at 1x), audio is muted while fast-forward is held and the exact volume is restored on release, with an optional single-threaded 3D fallback while held.
- **Flexible screen layouts and controls.** A pure DS-screen layout module ships handheld presets (Full Screen, PiP Tiny/Small/Auto, 4:3 Centered, Side by Side, Big+Small/Tiny, Stacked) with an in-game Screen Layout menu for screen gap and swap, per-slot .dfx shaders and crisp nearest-filtered integer scales. Controls add Live Display Rotation for portrait play (touch map follows), Portrait Controls (right stick as D-Pad with rotated face buttons), and an R3 virtual touch cursor over the bottom screen.
- **Power and back gestures in DRM mode.** A short power press triggers a real system sleep (pause the emulator, blank both panels, backlights off, PowerManager suspend, block until the power button wakes, then recommit the modeset and restore), a power hold raises DraStic-nano's own in-game overlay, and a back-hold exits gracefully to the XMB. The in-game overlay also adds Exit Game (graceful exit to the XMB), Restart Game (clean fresh relaunch) and Auto Load State on Launch (on by default) rows.

### Enhancements

- **Live video and audio settings with no restart.** Overlay video and audio settings apply in-game instantly: the config word is rebuilt, applied, and fast-forward and the master-state patch are re-asserted. Frameskip value, type and safe, plus mic and mic level, are now packed and honored, Hi-res 3D becomes a live toggle (fixing the hi-res-off top-left-quarter corner bug via a render-thread texture re-dim), and Frameskip is honored consumer-side (skipping the DS upload and shade on N of every N+1 vblanks while still page-flipping every vblank) since this libdrastic build never reads the native frameskip fields. Only audio latency still needs a relaunch.
- **Dual-screen frame sync defaults.** On devices with two built-in panels, DraStic-nano defaults to Frame Sync on (top and bottom phase-lock to the same frame) plus Hi-Res 3D and Threaded 3D on and 3D Edge Marking off. These are defaults only, applied before the prefs are read, so any option you changed still wins, and single-screen devices are untouched.
- **Restart Game and settings relaunch.** Restart Game now does a clean fresh relaunch (skipping the slot-9 autosave, forcing auto-load off for one boot and firing the relaunch handshake) instead of DraStic's in-process soft reset that the boot-race patch turned into a half-reset. A settings Restart to apply changes re-fires DraStic-nano in place with no XMB flash, reloading the ROM and resuming slot 9 instead of dumping you back to the XMB.
- **Launch, exit, volume and fade polish.** The volume slider follows the real system volume rather than the DS mixer, Back-hold gracefully exits to home, game input is ignored while the framework XMB overlay is shown, a corrupt save slot 9 is quarantined, and the overlay XMB fades to black on launch like every other app.
- **Non-Latin text and stable overlay chrome.** Overlay and RetroAchievements text now loads the same font chain the XMB uses (PS3 Rodin or the theme font, then the Noto CJK, Arabic, Thai and Hebrew faces) and picks per glyph the first face that has it, so Arabic, Chinese, Japanese, Korean, Thai and Hebrew render correctly instead of as tofu. The in-game overlay chrome is pinned to the panel install orientation, so changing Display Rotation turns the DS video and touch mapping but no longer rotates the menu.
- **Keyboard refinements.** Backspace on an empty buffer no longer dismisses the DS keyboard (it closes only on the confirm button or B/Back), and the button layout matches the gammaos-nano keyboard: A presses the key, X backspaces, B dismisses, Start submits, L toggles Shift and R switches to the symbol page.

### Bug fixes

- Fixed fast-forward running the game in slow motion and reintroducing the BG-layer rendering glitch: uncapped speed oversubscribed the GPU and collapsed below realtime, so the speed multiplier is capped (default 2x, tunable) and the master-state GPU-flag patch is re-applied after every config change, whose converter was clobbering 6 of the 13 GPU fast-path flags on each toggle.
- Corrected the fast-forward speed value to be a proper index into DraStic's interval table (the fastest working entry, index 5 at 5000us, is now the default) so capped fast-forward no longer strobed unexpectedly.
- Fixed the power button doing nothing in SurfaceFlinger mode: the framework had cleared app_launched once the thin host activity went stopped behind the renderer, swallowing the power key, so the SF session now re-asserts app_launched every frame and never captures the power node, letting PhoneWindowManager own power like any other app (short press sleeps and wakes, hold shows and hides the overlay XMB).
- Fixed the nano menu never returning when a SurfaceFlinger session exited: a real SF exit (not a relaunch) now clears app_launched and raises the overlay in wallpaper launcher mode exactly like a normal app exit, while Restart Game and settings-change relaunches are left alone.
- Fixed hold-back exit on real hardware, where the physical Back button arrives as the Menu action: it now uses the same press, hold and release timing as KEY_BACK, with the exit hold shortened to 2s.
- Fixed RetroArch Quick Resume and graceful-reboot resume so they work alongside the DS player Quick Resume.

</details>

<details>
<summary>GammaOS Next - the shared platform, every build</summary>

_Every GammaOS Next build (Full, Lite and Nano) shares one platform. This release makes that shared base far more capable: your NAS becomes local storage, the display shader engine grows a full custom-preset pipeline, virtual memory is now user-tunable, and a long list of boot, sleep, Bluetooth and streaming fixes make the whole system faster and more reliable._

### Key features

- **Network Shares (SMB, NFS, WebDAV and FTP)** mount your network storage as if it were a local drive. A new userspace FUSE daemon (gammaos-sharefs) runs one process per share, speaking SMB2/3 with NTLM, NFSv3, WebDAV and FTP, so a NAS folder shows up at /storage/<name> and behaves byte for byte like internal storage: emulators and file browsers can open files by path with no idea it is remote. Each share is bind-mounted into your app namespace, presented with the same ownership, mode, filesystem type and SELinux label as built-in storage. Shares are added and edited from nano Settings, the TV Settings GammaOS Toolbox and handheld Settings, each with protocol-appropriate fields, obfuscated passwords and pre-flight validation of what is missing.
- **GammaShares Storage Access Framework provider** publishes every mounted share as a SAF root, so the system file picker and any SAF-aware app can browse and search your network storage directly, with canonical-containment safety checks and working search.
- **Global Shaders display post-process engine** turns SurfaceFlinger's system-wide filter into a full custom-preset pipeline. Alongside the built-in CRT, LCD3x, LCD and Blur-Fill shaders, you can now load custom SkSL, GLSL and Vulkan presets in place from wherever they live, including RetroArch's own shader library, reading each preset's include, reference and LUT dependencies with no copying. Every custom shader's parameters are published dynamically so the UI builds a slider for each one, on both the GLSL and Vulkan chains.
- **User-configurable swap file** adds an optional swap file on /data that extends your RAM. Size it from the nano menu, TV Settings or handheld Settings (presets plus a Custom megabyte entry); a boot service creates, resizes or removes it idempotently at boot and instantly on any change, clamping to a sane maximum and checking free space first.
- **Display settings and LiveDisplay colour controls in nano** bring Brightness, LiveDisplay and Screen Saver into nano's Display Settings. LiveDisplay offers per-channel colour calibration, reading mode, saturation and Night Light colour temperature, exposing only the features your hardware actually reports.
- **Themed System Update (OTA) flow** for the XMB and DSi menus draws the check, available, download and preparing dialogs in each theme, then hands off to gammaos-ota to flash the partitions. The update stages itself in the background while a live Preparing percentage keeps the screen from ever going black, and the download verifies the decompressed image size against the manifest before writing any partition.
- **Per-display system keyboard** hosts the on-screen keyboard on the same panel as the focused app, so on dual-screen devices each panel gets its own keyboard over its own app. This is off by default so stock Android is unaffected, and nano opts in automatically.
- **Real Bluetooth connect and disconnect controls** in gammaos-net use the actual BluetoothDevice connect and disconnect calls, replacing the old radio-toggle workaround and adding disconnect for the first time.
- **Hardware screen rotation for the RG Rotate swivel panel** drives automatic display rotation from the panel's gpio-keys hall switch, fully described by properties so a new device needs no code change. The configured action (rotate, natural, screen-off, wake, launch or none) runs on the switch edge and updates rotation cleanly instead of freezing it, working even on nano's minimal-boot home, and a matching path handles devices that report the swivel as an EV_SW tablet-mode switch, driving the same rotate plus PSP clock summon.

### Enhancements

- **Faster network shares with read-ahead** make FTP and WebDAV genuinely usable. Reads now fill a forward window and serve later reads from it, taking a 4MB FTP read from 57 KB/s to 1.7 MB/s and WebDAV from 4.2 to 6.4 MB/s (and up to 10 MB/s after a further fix). The FTP window is adaptive, starting at 256KB and growing only on strictly sequential reads, so scanning a 35-track album dropped from 133.8MB and 237s to 54.6MB and 92.5s.
- **Correct modification times on WebDAV and FTP shares** stop a media scanner treating the whole share as brand new on every pass. WebDAV now parses last-modified as GMT and FTP parses both the Unix and DOS date forms, so change detection works and your library is not re-scanned wholesale.
- **Leaner Nano mode** trims resident memory by disabling unused Bluetooth profiles (which also frees ContactsProvider, about 27MB), skipping BinaryTransparencyService and no longer keeping the default NotificationAssistant resident (about 16MB), all without touching normal Android.
- **Smaller boot image on cellular-free devices** removes 2670 cellular telephony, IMS and radio-HAL classes from the zygote preload on devices with no radio, shrinking the boot image and the dirty pages every app inherits; the classes still load lazily if ever needed.
- **No MediaProvider volume scan in Nano mode**, since nano does its own file scanning and never uses MediaStore, removing pure overhead that could thrash a 1GB device into a freeze while single-file scans still work.
- **IME kept cold at idle in Nano mode**, so the roughly 46MB system keyboard is bound only while a real text field in a launched app is focused and released the moment focus is lost, without affecting typing.
- **Faster boot** on the TrimUI Brick from parallelising early init: the keystore2 earlyBootEnded command runs in the background instead of blocking init for 9 to 13 seconds, and vold's checkpoint queries no longer contend on the lock that command holds, moving boot_completed earlier.
- **Screen Rotation controls** exposing the full swivel-rotate property schema are added to the GammaOS Toolbox in Settings.
- **Multiple slide actions and a sleep delay** let one slide position run several actions at once (for example rotate and screen-off together) via comma-separated action lists, with a configurable delay before a slide-to-sleep.
- **Gradual dim before a slide-to-sleep**, ramping the brightness down over the delay so you can see it coming, cancelled and restored by the opposite slide, and hardened so a failing brightness call can never swallow the sleep.

### Bug fixes

- **OTA flasher reliability on low-RAM devices.** Partition writes now open with O_DIRECT instead of dropping the whole page cache, which used to evict running daemons' code and crash vold into an unbootable slot; the shrink and same-size write paths now run the device-mapper read-write reload so writes no longer fail with a permission error at offset 0.
- **DRM display resume and multi-backlight support.** After kernel resume the display could stay black because page flips returned EBUSY; a new resume-recommit discards stale flip events and re-runs a full mode-set per display at wake. Backlight handling now enumerates and drives every /sys/class/backlight node together (fixing the RG DS, whose nodes the old hardcoded path missed), with a self-heal that re-attaches a plane to a CRTC stuck busy.
- **Sleep no longer hangs and kills system_server.** The ColorFade screen-off animation is disabled, since in Nano mode its GL work blocked forever behind the DRM-direct renderer and stalled the display-off transition for 65 seconds until the Watchdog killed system_server; it is never visible in Nano mode anyway.
- **Streaming apps launch and stay up under Nano boot.** Disney+, BBC iPlayer and Prime Video now start because nano boot brings up the LocaleManager, GrammaticalInflection and MediaRouter services they resolve at startup, and Picture-in-Picture is correctly undeclared (nano runs apps as HOME tasks). During playback, an unsupported decoded-video buffer now logs and drops instead of a fatal abort, and nano's render watchdog is exempted while an app is foreground so a GPU-wedged app cannot cascade nano to a black screen.
- **Bluetooth controller crash-loop fixed.** Handheld Bluetooth controllers (Unisoc T618, MediaTek) that mishandle the APCF scan-filter extended-features read at scanner init, aborting the Bluetooth stack every few seconds, now skip only that read and stay up with zero aborts.
- **Battery drain asleep from a stuck Bluetooth wakelock fixed.** The kernel bluesleep wakeup source held the SoC out of suspend-to-RAM even with Bluetooth off, draining about 4 to 5 percent per hour; it is now released on screen-off (with Bluetooth off) and restored on wake, on both nano's own DRM-home sleep path and the framework-driven in-app sleep path, gated on rfkill and a kill-switch, and a no-op where the nodes are absent.
- **Deep sleep (ultra-low-power) toggle now actually activates.** Every writer now emits 0 or 1 instead of the word true, which never matched the vendor init check, and gammaos.rc normalises any legacy true/false at boot so existing devices self-heal and force-sleep fires as expected.
- **RG Rotate slide and hall sleep/wake corrected.** The lid slide no longer re-runs its sleep or wake actions on repeated or resume-replayed events, so a closed lid cannot re-sleep a power-wake and a glitch cannot wake the device on its own: actions apply only on a genuine level transition, the wake is debounced, a resync window swallows the phantom hall replay after a power-wake so the wake sticks, a wakelock is held across the debounce so it survives deep-sleep re-suspend, and nano's DRM sleep relights the panel on a slide-open instead of staying blank until a power press.
- **Streaming and launcher crashes during video playback fixed** on Unisoc hardware through the same Picture-in-Picture, hwui buffer and watchdog fixes noted above.
- **WebView, shortcut, install, audio and job-scheduling crashes under minimal boot fixed.** Nano boot now starts WebViewUpdateService, ShortcutService and LauncherApps, WiredAccessoryManager (so a 3.5mm headset routes audio off the speaker) and drives JobScheduler's missed boot phases; installs no longer crash system_server when the rollback manager is absent; and the NetworkPolicy app-idle and AMS/AppStandby checks are null-guarded so apps like WebView clients and Aurora Store stop taking down the UI.
- **GammaPad haptics and per-app profiles restored in Nano mode** by moving the vibration bridge out of the SystemUI-only block so the rumble socket and foreground-package tracker run in nano too.
- **32-bit apps on a zygote64_32 device restored** by removing a global override that force-stopped the secondary zygote, so a device shipping zygote64_32 (the TrimUI Brick) can run armeabi-v7a apps while zygote64 vendors stay 64-bit only.
- **Boot no longer wedges on a newer-API ART apex** (Anbernic rk3568 RG DS running API-35 ART on an API-34 system): the zygote USAP pool is pinned off so the matching fork path is used and app processes attach correctly.
- **Display orientation clamp with letterboxing.** WindowManager now forces the display rotation and letterboxes apps that cannot match it (a landscape-locked emulator asking for portrait stays visible letterboxed instead of black-screening), forcing at the app level to avoid wedging on a stale rotation, and Screen Orientation becomes the single owner of auto-rotate so the two controls can no longer desync.
- **RetroArch shader presets render correctly as a display filter.** CRT and handheld-LCD presets advertise a low synthetic content resolution while sampling the full frame so scanlines, curvature and grids appear, with the pass limit raised from 4 to 8 for popular 5-pass CRT families. Legacy GLSL ES 1.00 shaders (varying, attribute, texture2D, gl_FragColor) are aliased so they compile, recovering crt-pi and the wider CRT set. Preset bezel, mask and overlay textures are decoded through Skia and bound to their samplers (recovering crt-Cyclon's bezel), semantic size uniforms are always uploaded so dot-mask presets render, the filter is rotated into the panel's logical orientation so scanlines are not sideways on a rotated panel, and scanline density (fine, auto, coarse) is decoupled from the render resolution on both chains.
- **Resolution Scale is now a real base-resolution control.** It renders the source at a fraction of the display before the shader chain while keeping the chain output at display size so masks stay crisp, and adds distinct Auto and Full modes whose Auto target adapts to the panel (about 240 lines for CRT and LCD presets, sliding toward 1/4 on 1080p and up, held above a floor so easymode and geometry shaders keep working on any panel).
- **Network share faults found on device fixed.** These cover a mount dying about 20ms after coming up, a crashed daemon leaving a dead mount that blocked restart, large WebDAV and FTP writes being collected and sent whole on close, an empty upload on auth-retry, SMB errors read correctly so a wrong password reports as such, per-device password encryption made unique, FTP uploads given a fresh connection so a 4MB write arrives byte for byte even behind NAT, and an aborted FTP transfer discarding and rebuilding its handle so subsequent reads do not fail.
- **Network shares recover when the server comes back.** Restarting a NAS or dropping wifi no longer leaves SMB and NFS shares permanently dead: the reconnect test is inverted to assume the session died unless the error is a normal file error, and read, getattr and readdir retry once after reconnect so the first access after the server returns succeeds.
- **NFS timeouts no longer freeze the UI.** A dead NFS server used to block a single read for over ten minutes in uninterruptible sleep; the configured deadline is now applied inside libnfs so a read fails in about 11 seconds, with a 10s timeout and autoreconnect enabled.
- **Read-ahead correctness on shares.** A short read from the window (which a filesystem takes as end-of-file) no longer silently truncates 4MB and 64MB files, since a cache hit now requires the window to cover the whole request and only a real end-of-file returns short.
- **Shares present consistent storage semantics.** A share now bind-mounts into your app namespace and appears as ordinary storage; SELinux rules that never applied under enforcement (blocking File Explorer, media pickers and ROM scans from seeing SD cards and shares) are fixed with the correct label plus net_bind_service for secure NFS exports; permissions are forced to a single 0770/0660 root:everybody scheme whatever the server reports so NFS exports are no longer silently unwritable; the SAF search implementation is completed; and switching a share off now takes its mount down cleanly with a gentle kill and cleanup pass instead of leaving a stale directory that failed every access until reboot.
- **DrasticSf packaged into the TV product, with the tinyalsa command-line tools shipped platform-wide.** The DrasticSf host app is added back to the TV product package list so a DS game launch through the SurfaceFlinger backend and quick-resume handoff resolves to a real app again, and the tinyalsa command-line tools (tinymix, tinyplay) are added to base and the TV product for on-device audio bring-up.
- **libstagefright surfaces container metadata** so native clients get container-level title, artist, album, genre, year and track tags plus embedded album art from AMediaExtractor instead of a filename fallback.

</details>

---

## v1.3.2 (May 2026)

A stability and compatibility release focused on lock screen reliability, Nano boot improvements, and input fixes.

### Fixed
- **Lock screen unlock loop on software keymaster devices** (e.g. AYANEO Pocket AIR Mini): entering the correct PIN/password/pattern crashed SystemUI in a loop instead of unlocking. Root cause was the HIDL Keymaster 4.0 compat layer rejecting auth tokens for SID-bound synthetic password keys. The SP protector key now skips auth-binding when the keymaster security level is SOFTWARE - the inner credential-derived encryption layer still protects the blob. Devices with hardware-backed keymaster/KeyMint are unaffected.
- **GammaPad grabbed the touchscreen when no controller was defined**, leaving the user with only a mouse cursor and no touch input. When `persist.gammaos.gamepad.devices` was empty, `shouldGrabDevice()` returned true for all devices, bypassing gamepad capability checks. Now returns false so only devices passing the standard stick-axes + gamepad-button checks are grabbed.
- **`locksettings verify` crashed in Nano minimal boot** with a NullPointerException on TrustManager and DevicePolicyManager. Added null guards in `LockPatternUtils.reportSuccessful/FailedPasswordAttempt()`.
- **Libretro Quick Resume preview** broken for zip ROMs, CE storage race on early boot, and RZIP save state format not recognised.
- **SensorService crash-loop** on Nano boot from residual boot timing log calls.

### Added
- **Nano CE auto-unlock**: when a PIN/password/pattern is set in normal Android, the credential is cached in DE storage. On Nano boot, a new `nano-ce-unlock` service reads it and verifies against LockSettingsService, unlocking CE storage so game saves and ROM data are accessible without the Android lock screen.
- **Boot animation** with 60 fps fade-in/out and XP-style loading bar.
- **Rockchip DP and HDMI audio output**: auto-detects Rockchip boards via `ro.hardware` and registers external audio devices on hotplug. DP over USB-C registers as SPDIF (matching the vendor HAL's internal mapping of the `rockchipdp0` card), HDMI registers as DEVICE_OUT_HDMI (for boards with the `rockchiphdmi` card via DTBO). Preferred routing: HDMI > DP > speaker, with independent hotplug tracking and automatic fallback to speakers on disconnect.

### Fixed
- **WiFi unable to connect on Rockchip devices**: `customization.sh` killed `tee-supplicant` on every boot, breaking the OPTEE-backed KeyMint HAL. All `keystore2` key generation calls hung indefinitely, preventing WPA authentication. Removed the `tee-supplicant` kill so the TEE stays available for cryptographic operations.
- **logcat permanently broken and app launches delayed on Pocket AIR Mini** (GApps build only): logd's reader thread called `waitForService("logcat")` when a privileged Google Play Services process connected to the log socket, deadlocking `logd_lock` and blocking all future log reads plus any code path that writes to logd. Fixed by starting `LogcatManagerService` in the Nano minimal boot path so the binder endpoint is available immediately.

---

## v1.3.0 / v1.3.1 (April 2026)

This is a milestone release: a brand-new **boot-to-game** experience called **GammaOS Nano**, a full **in-place OTA update system**, a **native gamepad daemon** that replaces the older input plumbing, a **Settings Toolbox** that finally exposes GammaOS's hidden `persist.gammaos.*` knobs to end users, and a mountain of stability and boot-speed wins underneath.

**First device release: Anbernic RG Vita Pro.** This is the first handheld to ship with GammaOS Next v1.3.0 and the first device to get a **factory overclock** baked into the build: A72 big cluster raised from 2208 to 2304 MHz, Mali-G52 GPU from 900 to 1100 MHz, A53 voltage retuned for higher sustained clocks under thermal load, delivering up to **+33.6% sustained throughput** on hot runs. The Vita Pro has no active cooling, so a small aftermarket heatsink is recommended to hold those clocks for longer.

<details>
<summary>New: GammaOS Nano - instant boot to games</summary>

> **Big picture:** handhelds spend tens of seconds booting a full Android stack you never interact with. Nano carves out a native, minimal boot path so you power on and see your game or XMB menu within a few seconds, then the rest of Android quietly comes up in the background.

- **Added - Minimal Android runtime (`sys.gammaos.minimal_boot=1`):** skips ~120 non-essential SystemServer services (print, NFC, TV, MIDI, WebView preload, dreams, wallpaper manager, secondary zygote preload, etc.) and parallelises zygote startup. On RG DS this cuts cold boot from ~168 s to ~27 s to `sys.boot_completed`, with SystemServer‑to‑RetroArch in about 1.6 s.
- **Added - PS3/PSP-style XMB menu** rendered natively (FreeType glyphs, mixed text/emoji batching, flowing-wave background, stick navigation, hold-to-repeat with 350 ms initial / 45 ms steady, black-outlined text). The whole engine is split across seven focused TUs (`NanoMenu*.cpp`) instead of one 9 000-line file.
- **Added - Columns you actually use:** Recently Played parses RetroArch `content_history.lpl`; a search column with a 5x10 OSK; Applications column backed by a SystemServer-generated label cache; a pinned Settings column (leftmost) with Wi-Fi and Bluetooth full-screen overlays.
- **Added - Native libretro runner:** `LibretroRunner.cpp` dlopens a core `.so` directly into the Nano EGL context before zygote even starts. You see a playable game preview around T+3 s, then hand off seamlessly to full RetroArch when the framework is ready.
- **Added - Native Drastic runner (`drastic-nano`):** standalone init service that runs DraStic with real audio using its actual `/data/user/0/com.dsemu.drastic` data directory. Drops first DS frame at T+1.5 s (down from 15 s) via in-memory patches that skip the blocking `slCreateEngine` audio init and fix the BG-layer rendering bug. Includes touch/stylus input (real `gt9xx-0` node, DS 256x192 scaling), correct button slots after reverse-engineering DraStic's keymap, stick-as-DPad layering, overlay menu with runtime shader switching, and dual-DSI Frame Sync for phase-aligned panels.
- **Added - Dedicated `drastic-android-mod` APK** (six smali patches) replaces stock r2.6.0.4a: ESC saves to slot 9 and `finishAffinity()`, autosave on any exit, A/B remap, detail-panel ENTER bypass. Means closing the game never loses progress, Quick Resume always has a fresh state, and controller navigation works throughout the app.
- **Added - DRM direct-output path:** while Nano owns DRM master, NEON-blitted AHB buffers with DRM PRIME zero-copy scan directly to the panel. Per-frame flip work drops from 3 ms to 150 us; triple-buffer AHB ring with per-slot EGL fences kills microhitches; per-CRTC page-flip pacing cuts secondary-display EBUSY noise from 76/min to 1/min. Result: a buttery 60 fps XMB and Quick Resume preview even on thermally-constrained handhelds.
- **Added - Quick Resume that survives reboots:** `persist.gammaos.nano.qr_prepared` is primed at launch (before any reboot), cleared on clean exit, and FUSE-mount-gated (`isQrRomStorageReady`) so external-SD ROMs never fail to resolve. Applies only to Drastic + RetroArch launches; Boot Android / Recovery / Safe Mode / XMB apps all clear it so you never auto-resume a stale game.
- **Added - Quick Resume preview controls:** during the live Quick Resume preview, **short-press BACK** hides the "Quick Resuming..." overlay text so you can keep playing on the preview with no visual clutter, and **long-press BACK (3 seconds)** exits the game and returns to the Nano menu. All other buttons (including SELECT) are forwarded to the game as normal input.
- **Added - Quick Resume toggle (R1):** pressing R1 inside the Nano menu toggles Quick Resume on/off, with a green/red dot indicator and "Quick Resume" label in the top-right corner of both menu layouts. State persists via `persist.gammaos.nano.quick_resume`.
- **Added - Menu-layout toggle (L1):** inside Nano, pressing L1 toggles between the **XMB** layout (PlayStation-style cross-media bar with columns, settings overlays, and battery/time/WiFi/BT HUDs) and a simpler **List** layout. Choice is remembered across reboots via `persist.gammaos.nano.xmb_mode`.
- **Added - Multi-path ROM scanner** with case-insensitive folder matching across internal + SD storage, async threaded scans, SELECT manual refresh, 30 s background re-scan, and a 60 s post-boot grace + path-count guard so a late-mounting SD card cannot wipe your library.
- **Added - Per-display wallpaper split** (nano renders wallpaper only on secondaries, XMB only on your chosen primary via `persist.gammaos.nano.primary_display`) plus `drm_flip_h/_v` props to correct mirror-mounted panels.
- **Added - Battery + time + Wi-Fi + Bluetooth HUD** at 0.5 Hz, brightness/volume HUDs driven through real AudioService (so `volume_music_speaker` actually persists), and a full Power menu (Sleep / Shutdown / Boot Android / Recovery / Safe Mode / Boot Nano) with inline brightness slider.
- **Added - Wi-Fi and Bluetooth in minimal boot** via opt-in `persist.gammaos.nano.wifi=1`: a `gammaos-net` root helper bridges Wi-Fi/BT calls, auto-confirms SSP/PIN pairing, retries failed LE/BR-EDR on the opposite transport, and survives stale `opPackageName` via an AVRCP absolute-volume fallback.
- **Added - SensorService started unconditionally in minimal boot** so SDL emulators (PPSSPP, vita3k) no longer hang on `ASensorManager_getInstance`.
- **Added - DE cache quick-resume**: ROMs, cores, configs and saves copied to `/data/system/nano_cache/` and accessed directly (no bind-mounts), with delta-sync and ROM-mismatch guard so re-launches stay snappy.
- **Added - Native libretro + Vulkan shader chains** for RetroArch `.glslp`/`.slangp` presets (26/116 CRT and 36/80 handheld LCD shaders compile natively), plus a custom Vulkan-GLSL-to-SkSL transpiler for multi-pass chains with `#pragma parameter`, LUTs, and loop conversion.

### Fixed
- **No more black screen in normal boot** when Nano's DRM takeover races SurfaceFlinger: `StartPropertySetThread` now waits for persist-props readiness and only starts `gammaos-nano` when the skip-nano flag is clear.
- **No more SystemServer crash on game launch:** added an `sNanoLaunchInProgress` re-entry guard so `forceStopPackage` cannot recurse into `startHomeOnTaskDisplayArea` and blow the stack.
- **No more 20 s hang on game launch:** the synchronous `setclock_max.sh` CPU-pinning script now runs in the background.
- **Lost controllers after hotplug fixed:** tighter `IN_DELETE` matching plus a 1 Hz defensive sweep re-enumerates `/dev/input/event*` so a disconnected Xbox pad never stays gone.
- **No more orphan emulator processes** hogging an RT CPU core after you exit a game.
- **Input bleed-through blocked** via a timestamp fence on `InputDispatcher` plus a boolean gate cleared only on true focus entry.
- **Quick Resume reliability:** survives power-menu reboots, no longer reads stale props, handles legacy XMB cache format, and clears `qr_prepared` when you exit back to Nano.
- Dozens of smaller Nano fixes: XMB icons clipped in HWC mode, QR text collapsed to origin in HWC, overlay VBO leak ("Quick Resuming..." missing on dual screens), loading screen upside down in DRM, half-speed libretro preview, drastic forced-tall desync after exit+re-entry, `LockSettingsService` NPE loop, wallpaper persistence, FX shader stutter on low-precision GPUs, orphaned bootanim frames rendering over the Nano menu, and more.

</details>

<details>
<summary>New: GammaOS OTA - in-place updates, no recovery hop</summary>

> **Big picture:** old-school OTAs reboot into recovery, sideload a zip, verify, then reboot. GammaOS OTA flashes the full system image in place, on the running device, with a full-screen progress UI and no trip through recovery. Optimised for small-RAM handhelds that cannot buffer a full system verification.

- **Added - `gammaos-ota` native binary** with EGL/GLES2 UI, FreeType text, gamepad/keyboard/touch input, and a file-picker for manual package selection. SurfaceFlinger is kept alive throughout the flash so you always see progress.
- **Added - Direct block-device writes to RO-mounted partitions**, with a tmpfs bind-mount over `/system/bin` and `/system/lib64` to avoid page-cache conflicts, and a decompress-to-`/data`-then-stream strategy for low-RAM safety.
- **Added - Logical partition (super) flash end-to-end:** authoritative extents via `liblp ReadMetadata`, pre-resize cache before framework stop, `dmctl replace` to reload the dm-linear table without the DM read-only flag, tmpfs staging at `/data/gammaos-ota-stage`.
- **Added - Low-RAM-safe flashing:** vendor bind-mount, triple `drop_caches` on framework stop, periodic flush every 256 MB during writes. Verified on 1 GB devices.
- **Added - `O_DIRECT` SHA-256 readback verification** with a smart skip for mounted logical partitions so 3.7 GB system readbacks never trigger an OOM kernel panic.
- **Added - Full/Lite variant routing:** `ro.gammaos.variant` (lowercase `full`/`lite`) is slotted into the manifest URL (`https://ota.gammaos.sh/api/v1/{device}/{variant}`). `tdgsi_arm64_ab` no longer leaks into URLs.
- **Added - Dedicated compatibility check:** OTAs now validate against `ro.gammaos.build.version` (1.3.0) instead of `ro.lineage.build.version` (21.0), with `>=` comparison so point releases install cleanly.
- **Added - `gen_ota_package.sh`** packaging script with parallel XZ compression, SHA-256 hashing, widened partition list (`system_dlkm`, `vendor_dlkm`, `odm_dlkm`, `vendor_boot`, `vbmeta_system`, `vbmeta_vendor`), and build-time minimum-battery gating.
- **Added - Updater hand-off polish:** the in-app progress dialog stays visible until `gammaos-ota`'s fullscreen overlay renders, so there is no perceptible blank window between the two.
- **Added - Dedicated `gammaosota` SELinux domain** (mirrored to 34.0 and 202404 prebuilts).

### Fixed
- Display-version truncation in build strings (`GammaOS Next Lite v1.3.0` now survives Make's whitespace splitting).
- A/B fallback tries both slots with `blockdev --setrw` for physical partitions.
- Correct partition index passed through to UI so progress bars match the partition actually being written.
- Unreliable per-SoC battery sysfs removed from runtime - minimum battery is enforced at package-build time instead.

</details>

<details>
<summary>New: GammaPad - native gamepad daemon with full UI</summary>

> **Big picture:** gamepads on Android have never been great - partial `.kl` mappings, missing per-app profiles, broken triggers, no combo keys, clunky mouse mode, no calibration. GammaPad replaces the whole stack with a native daemon that exclusively grabs physical pads, merges them into a single clean virtual device, and exposes everything in Settings with a live input tester.

- **Added - Native daemon** (`frameworks/native/services/gammapad/`) that `EVIOCGRAB`s physical pads, runs `.kl` parsing with heuristic fallback, does per-axis calibration with circular deadzones and inversion, supports axis-to-button triggers with hysteresis, bidirectional analog/DPAD conversion, virtual/passthrough blacklists, and forwards force feedback. Config hot-reloads via `config_version` bump - you never need to re-plug.
- **Added - Full Settings UI** with live input tester, multi-step calibration wizard, remap dialog with physical-input detection, activity picker for the Launch Activity action, and per-app profile management with an icon-based picker.
- **Added - Button combo mapping** (Select+Start etc.) and **per-app profiles** tracked via TaskStackListener on a 300 ms foreground re-check.
- **Added - Mouse mode you can actually use:** virtual multi-touch (Protocol B, slot cap at 1 for reliable drag), 1:1 cursor-follow, framework acceleration skipped, cursor-fade prevented, coexisting hover + virtual touch, configurable scroll speed, Select+R1 hold toggle, per-display orientation via `primary_touch_orientation`.
- **Added - Hides physical device nodes while captured** (default on). Your gamepad disappears from `/dev/input/` entirely while the daemon has it, with state-file-based crash recovery and a `gammapad_restore` binary for clean shutdown.
- **Added - Circle-to-square stick expansion** (so ±32767 is reachable at diagonals on square-gate sticks) and per-device preset normalisation (so Xbox BT PID 0x0b13 and other PIDs both land on the layout SDL/GameMaker expects).
- **Added - Direct force-feedback output mode** that writes `FF_RUMBLE` straight to the kernel device (e.g. `sc27xx:vibrator`), bypassing the 25 ms binder IPC.
- **Added - "Launch Activity" button action** (ordinal 12) - bind any hardware key to any app/activity, selected via an activity picker with search.
- **Added - Screen Mapping:** on-screen overlay editor that maps gamepad buttons, sticks, and DPAD to multi-touch, per-app, with radial selector, per-button colours, bounding-box resize, pinch-zoom, tap-to-delete, smart non-overlap placement, opacity slider, QS tile toggle + long-press editor, and 25-language translations.
- **Added - Controller calibration moved into SetupWizard** as a 5-step inline flow with right-stick auto-detection on every motion event, so you are not fighting controls before the device is even set up.
- **Added - 65 locales** of translations covering GammaPad, JoystickLedPicker effect labels, combo/per-app strings, and every new UI string.

### Fixed
- Right-stick axes now always use full signed 16-bit normalisation regardless of `.kl` remapping (stopping half-range right-stick output).
- Bipolar stick normalisation correctly applied when GAS/BRAKE triggers are present but RX/RY sticks are not.
- KEY_UP/DOWN/LEFT/RIGHT correctly converted to `ABS_HAT0X/Y` on devices that expose DPAD as keys but no hat axes.
- Vibration double-scaling eliminated; calibration deadzone slider now 0-50 % instead of raw 0-8192 with correct display alignment.
- Remap dialog no longer dismisses on BACK (captures both down + up events for non-touchscreen keys); HOME capture works via `sys.gammaos.gamepad.capture_mode`.
- Mouse-mode cursor lands correctly on rotated displays (pre-applies inverse rotation before InputFlinger's ROT_270).
- Short + long HOME press in RetroArch now sends ESC, mirroring BACK behaviour.

</details>

<details>
<summary>New: Settings, UX &amp; platform features</summary>

- **Added - GammaOS Toolbox in Settings:** surfaces 147 `persist.gammaos.*` knobs grouped by Display, BFI, CRT Shader, Dual-Stack, External Display, Multi-Display, IME, Audio, Gamepad, RGB LED, Launch Guard, System, Power, RetroArch, and USB/Docking. Type-appropriate Switch / List / EditText controls, a clear "advanced users" banner, and 58-locale translations. *Why it matters:* hundreds of hidden tuning knobs are finally visible without `setprop`.
- **Added - Lite / Full variant tag** baked into `PRODUCT_MODEL` and the display version string (`GammaOS Next Full v1.3.0` / `GammaOS Next Lite v1.3.0`), so it's obvious at a glance which build you are running and OTAs route to the right variant.
- **Added - Display settings** gained Reading Mode (via LineageHardwareManager `FEATURE_READING_ENHANCEMENT`), Color Calibration (RGB+saturation seekbars through LiveDisplayManager), and Custom Resolution (via `IWindowManager.setForcedDisplaySize`).
- **Added - DPAD / gamepad navigation** across Settings homepage (focus-stealing removed, auto-collapse of the toolbar on DPAD input) and Quick Settings (full navigability with auto-expand from QQS, focus initiation, page-boundary navigation, dark-orange focus indicators, no escape to footer actions). *Why it matters:* handhelds without touchscreens can now fully operate Settings and QS.
- **Added - Phone-taskbar gating** via `persist.gammaos.taskbar.phone` with a real-time toggle, so form factors that need the taskbar off can kill it without a reboot.
- **Added - QS tile blacklist** (`persist.gammaos.qs.blacklist`, comma-separated with `_0`.._4` fragments) filters both the legacy QSTileHost and new `UserTileSpecRepository` pipelines. Per-device QS layouts without forking SystemUI.
- **Added - Lockscreen disabled by default** for a console-like power-on experience; users still opt-in via Settings → Security.
- **Added - `adbd` always root** from boot with no Developer Options toggle required.
- **Changed - PRODUCT_MODEL rebranded** from "TrebleDroid with GApps" / "TrebleDroid vanilla" to "GammaOS Next Full" / "GammaOS Next Lite".
- **Changed - Daijisho bumped to 1.8.1 (426 split APKs)** so Play signature and future updates persist; **PPSSPP to 1.20.3** (official signed); DraStic config refreshed (DefaultLayout=1, RotationMode=0, ExtDisplayBorder=5, LC_2.dat, per-game Pokemon DP layout); `setup.sh` auto-grants RECORD_AUDIO + BLUETOOTH_CONNECT to DraStic on first boot.
- **Changed - Translations expanded** across LineageParts, Settings, frameworks/base, SetupWizard and all custom GammaOS apps (25-65 locales).

### Fixed
- **7-second SurfaceFlinger boot stall** rooted out: `getBootDisplayModeSupport()` (a synchronous binder on the SF main thread) is deferred to lazy init, and `EventThread` replays hotplug events for late-registering clients. DisplayManagerService `onBootPhase` drops from 6636 ms to 111 ms; PackageManagerService starts 6.2 s earlier.
- **MediaTek HWC BliterNode crash on boot** mitigated via a time-limited `debug.sf.disable_hwc_overlays` workaround scoped to affected SoCs (mt6761-mt6785, mt8766-mt8768). Starts as a 10 s window, extends until `persist.gammaos.setupwizard_run=0` and provisioned, then another 10 s grace. Earlier permanent-latch version replaced.
- **Bluetooth LE pairing** fix for MediaTek controllers with a broken Supported Commands bitmask (byte 37=0x00 falsely reporting no LE extended support). Uses LE-features bit 12 as fallback detection; synthesises `CommandStatus` from `CommandComplete`; legacy `LE_CREATE_CONNECTION` fallback with scan-disable + direct peer addressing.
- **Bluetooth crash loop on malformed HCI responses** (MT6785 especially) fixed by dropping a redundant ASSERT that fired before the existing `IsValid()` guard.
- **`hwcomposer` rotation crashes** tamed with `persist.gammaos.rotation_cooldown` (opt-in), SF skipping 5 HWC frames on orientation change, a 2 s GPU-only window, and a 1.5 s WMS rotation cooldown.
- **STREAM_MUSIC volume now persists** across reboots: the multi-display volume controller seeds FROM the authoritative global stream on boot instead of overwriting it; `FLAG_FROM_KEY` / `SHOW_UI` gates removed so `cmd audio` and programmatic sets stay in sync with UI.
- **Timezone selection** now applies when Settings is launched from a third-party launcher (Daijisho etc.) - picker fragments call `TimeZoneDetector` before `finish()`.
- **APEX signing details cached** across boots at `/data/system/apex_sig_cache.bin`. PMS scan 1.8 s → 1.6 s, PMS ready ~300 ms earlier.
- **KPOC (offline charging) backlight** now controlled via the AIDL/HIDL Light HAL on MediaTek SoCs, with a prime-to-nonzero hack so the subsequent set-to-0 is honoured. Power-press re-enables BLED.
- **Tablet/taskbar mode** no longer leaks into gesture and 2-button nav (`shouldCreateNavBarAndTaskBar` gated on 3-button mode; Trebuchet `isTaskBarEnabled` gated on `isTablet`; live recheck on mode change).
- **SetupWizard** recovery page removed; right-stick preview runs on every motion event so it works before calibration; button clipping fixed in immersive mode; `FLAG_KEEP_SCREEN_ON` added throughout.
- **GammaEQ stopped hammering property_service** from the audio mix loop: atomic cache collapses redundant writes; self-heal throttled to 100 ms via a `thread_local` timestamp. Audioserver CPU drops from ~25 % to near-zero per mix buffer.
- **Build fingerprint shortened** to fit `PROP_VALUE_MAX` (91 chars) so apps reading `__system_property_get` (e.g. Prince of Persia) stop crashing.
- **`SideFpsEventHandler`** null-checks `FingerprintManager` before use (stops system_server crashing on devices that report `FEATURE_FINGERPRINT` without a HAL/service).
- **`RenderEngine`** retries EGL init when GPU drivers aren't ready at boot.
- **Non-blocking `rw-system.sh`** via `rw_system_early` service (saves ~2 s); duplicate `vndk-detect` exec removed. Total boot on AYANEO Pocket AIR Mini (MT6785) cut from ~31.5 s to ~24.6 s.
- **3 GB low-RAM optimisation:** build-time removal of DeskClock, PrintSpooler, PrintRecommendationService, ManagedProvisioning, DeviceAsWebcam, StatementService, CalendarProvider, AudioFX. Cached-process kill grace 600 s → 0 s. `phh-on-boot.sh` disables APEX bloat on first boot. 60 s compaction loop pushes cold pages to ZRAM. Vendor build.prop tuned (`heapgrowthlimit=96m`, `heapsize=192m`, PSI-based LMK). Idle RAM drops from 1200 MB to 800 MB.
- SELinux: property contexts added for `sys.gammaos.*`, `ro.gammaos.*`, `sys.gamma_tweak_update`; broad `appdomain` grants to GammaEQ/speaker-route props; 34.0 and 202404 prebuilts synced; new `gammaosota` domain; `gammaossetupwizard.te` added; `gammaoscustomization.te` updated.

</details>

---

## v1.2.2 (February 2026)

A **DualStack-centric** release. DualStack goes from a foundational feature to a real dual-screen gaming UX with per-screen controls, plus new Launch Guard and Secondary Display Launch tiles for the handhelds with two panels.

<details>
<summary>New features</summary>

### DualStack

> **Why this matters:** dual-screen handhelds (RG DS, DS-style devices) need per-screen volume, per-screen brightness, and IME routing to feel like real two-screen consoles instead of one stretched Android display.

- **Added - Per-screen volume control (#140).** New `GammaMultiDisplayVolumeDialog`, `GammaMultiVolumeStore`, AudioService + PlaybackActivityMonitor hooks, WindowManager APIs - each display holds its own media volume while DualStack is active.
- **Added - Per-screen brightness adjustment (#141).** New `GammaSplitBrightnessTile`, per-physical-display `LocalDisplayAdapter`, brightness strategy selector honours the split.
- **Added - Force IME to a specific screen (#189).** InputMethodManagerService, DisplayContent, and WindowManagerService route IME windows to the configured display.
- **Added - Hide SystemUI during DualStack (#216).** Toggle in the DualStackControl app for clean in-game blanking.
- **Added - Full clean kill of background processes on DualStack launch (#170 / #194).** Tears down every non-whitelisted process at DualStack app start, with an expanded sweep covering both displays.
- **Added - RetroArch clean-exit handshake on DualStack launch (#172).** Prevents orphan emulator instances.
- **Added - DualStack apps run at top priority (#173).** Per-process priority/scheduling boost on the active DualStack app.
- **Added - Multi-prop whitelist (#214).** `persist.gammaos.dualstack.pkgs` now supports numbered continuation (`_1`, `_2`, ...), so the allowlist can exceed a single property's length limit.

### Launch Guard &amp; Secondary Display Routing

> **Why this matters:** handhelds accidentally launching Google apps or vendor junk on a secondary display was a recurring annoyance. Launch Guard blocks unwanted launches; Secondary Display Routing pins specific apps to the secondary panel on purpose.

- **Added - Launch Guard app + Secondary Display Control app (#212)** - two new standalone platform-signed apps (`com.gammaos.launchguardcontrol`, `com.gammaos.secondarydisplaycontrol`) with full layouts, shared per-app row UI, and companion SystemUI QS tiles (`LaunchGuardTile`, `SecondaryDisplayAppsTile`).
- **Added - Secondary Display state QS tile (#209)** to toggle the secondary display on/off directly from Quick Settings.
- **Added - Secondary-display default app picker in Settings → Apps (#206)** with `SecondaryHomePicker`/`SecondaryHomePreferenceController` and auto-launch on the secondary display.
- **Added - Multi-prop whitelist for Launch Guard and Secondary Display Routing (#215)** using the same `_1`/`_2`/... continuation scheme.

### Other

- **Added - Android TV build target** (`AndroidProducts.mk` entries + per-variant `lineage_tv_a64_*` makefiles + rewritten `generate.sh`) so every existing flavour has a TV counterpart.
- **Added - GCore+ (Core+) initial A14 patches** for older-SoC devices: device/google/atv product definitions, TV framework overlay tweaks, SDK excluded-core-hardware permission list, phh Treble TV overrides for A14.
- **Added - `sys.gammaos.usb.connected` prop** derived from the sticky `ACTION_USB_STATE` intent (OR of device and host) for cleaner USB-aware behaviour.
- **Added - Background-process limit prop for RG DS (#169).**
- **Added - `/storage` traversable for any app (#149)** - `init.rc` + vold patched so any app can list `/storage` without hitting the zygote mount-namespace restriction.
- **Added - New CRT/LCD shader pipeline:** new `GammaLcdShader` Skia filter, rewritten `GammaCrtSimple` and `GammaLcd3x`, ShaderControl UI vastly expanded.
- **Added - Apache License 2.0** at the repository root.

</details>

<details>
<summary>Changes</summary>

- **GammaShader performance optimisations** across the system-wide pipeline.
- **DualStack stability + scheduling pass (#177):** DisplayManagerService, DualStackController, RootWindowContainer and WindowManagerService reworked so stale processes are reaped consistently and the DualStack transition is idempotent. Net 700 fewer lines of code in DualStackController.
- **"Display over apps" restriction disabled (#182)** - Settings `Utils.java` returns the relaxed result for the gate.

</details>

<details>
<summary>Bug fixes</summary>

- **SystemUI aspect-ratio in DualStack (#139)** - no more stretched/squashed UI when the stack layout changes.
- **GammaEQ audio-preview delay (#210)** - MainActivity reworked, `preview.mp3` replaced with a larger `preview_fast.wav`, follow-up stability pass on the preview-playback race.
- **Recents previews + Recents-not-showing-on-trigger** fixes across NavigationBarControllerImpl, TaskbarActivityContext, AbsSwipeUpHandler, OverviewCommandHelper, TaskViewSimulator, RecentsView.
- **Trebuchet taskbar alignment/sizing (#207).**
- **Disabling the secondary display no longer blanks the primary (#208).**
- **SyncThing access to restricted directories (#142)** - StorageManagerService + vold `Utils.cpp` / `EmulatedVolume.cpp` / `PublicVolume.cpp` whitelist it against the restricted-dir check.
- **GCore+ stability + unwanted lockscreen fix** - `StatusBarStateControllerImpl` / `KeyguardStateControllerImpl` suppress the lockscreen path when the NoKeyguard TV overlay is active.
- **120 Hz / 60 Hz work-in-progress commit** plus MediaTek offline-charging groundwork lays the foundation for the stability wins in v1.3.

</details>

---

## v1.2.1 (December 2025)

A short release focused on the D8300 display pipeline plus a Magisk refresh.

<details>
<summary>New features</summary>

- **Added - Half-4K external display flag.** DisplayManagerService can mark an external display as forced half-4K and reapply the forced size with retries on hotplug, with a generation counter so a late retry never stomps a freshly re-attached display. Source modes at or above 3840x2160 are halved; non-4K sources are untouched.
- **Added - D8300 120 Hz vsync / BFI enforcement.** On refresh-lock toggle, SurfaceFlinger resyncs to real hardware VSYNC, reapplies phase config, disables synthetic VSYNC, clears layer history, requests a full-damage repaint, and forces the pipeline hot so Black Frame Insertion stays stable. `ro.surface_flinger.primary_display_orientation` is now always honoured over vendor-reported orientation.

</details>

<details>
<summary>Changes</summary>

- **`persist.gammaos.refresh.lock` hardening:** scheduler-side refresh-rate heuristics suppressed while locked, RefreshRatePolicy holds the locked rate across windowing changes, VsyncModulator cannot silently drop cadence to ~60 Hz on a 120 Hz panel.
- **Magisk updated** (both `magisk.tar.gz` and `magisk2.tar.gz`).
- **Trebuchet all-apps drawer** column/row math fixed for 1:1 aspect-ratio panels.

</details>

<details>
<summary>Bug fixes</summary>

- **D8300 hotplug races** on both Audio and Display: DisplayManagerService, ActivityTaskManagerService, DisplayAreaPolicy, DisplayContent, RootWindowContainer, and the Performance QS tile hardened so same-cycle plug/unplug no longer leaves the window hierarchy bound to a stale display.
- **GammaEQ speaker-route flag stuck at 0 after hotplug** - `sys.gammaeq.route.spk` can now only be cleared by mixer-style output threads (MIXER / DUPLICATING / SPATIALIZER / BIT_PERFECT); any output thread may assert "1" whenever speaker is in the output device set. Stops GammaEQ going silent on speaker until reboot when a transient DIRECT/OFFLOAD thread lost a race with the mixer thread during headphone unplug.

</details>

---

## v1.2.0 (December 2025)

A major feature-expansion release: the first cut of **DualStack** for multi-display handhelds, a system-wide **shader pipeline (GammaShader)**, a **Black Frame Insertion (GammaBFI)** engine for motion clarity, **GammaRGB** rewritten as an in-process framework sampler, an **audio EQ (GammaEQ)**, and a long list of UI, orientation, HDMI, and taskbar improvements from the v1.0→v1.2 development cycle.

<details>
<summary>New: DualStack - initial multi-display emulation framework</summary>

> **Why this matters:** dual-screen handhelds are powerful but painful on stock Android - everything assumes one display. DualStack gives apps a real second SystemUI, per-app resolution targeting, and lifecycle management for the second screen.

- **Added - `DualStackController` (~640 LoC)** plus hooks in DisplayManagerService, DisplayContent, DisplayRotation, ActivityTaskManagerService, RootWindowContainer, WindowManagerService and StorageManager - the foundation for running two independent app stacks, one per display.
- **Added - DualStackControl user-facing app** and a DualStack Quick Settings configuration tile.
- **Added - Per-app resolution enhancement** path for DualStack via ActivityRecord override.
- **Added - RetroArch secondary-display override** (`GammaDualFocusTile`, ActivityStarter + RootWindowContainer mods).
- **Added - Secondary-screen application lifecycle** management (start options, pause/resume, finish semantics).
- **Added - Secondary-screen live wallpaper support** (WallpaperManagerService + SecondaryDisplayLauncher).
- **Added - Secondary-display launcher override prop** (`persist.gammaos.secondary_home`).
- **Added - Per-display rotation + per-device touch→display mapping** via runtime props (`persist.gsf.rot.<displayId>`, `persist.gsf.sec_rot`, `persist.gif.map.<device>`, `persist.gif.map.uid.<device>`, `persist.gif.map.port.<device>`, `persist.gif.rot.<device>`).
- **Added - Unique display names** so ES-DE and similar apps can target "the other" display by name.

</details>

<details>
<summary>New: GammaShader - system-wide post-processing</summary>

> **Why this matters:** retro and emulator fans want CRT masks, LCD grids, and scanline effects across the whole UI, not just inside RetroArch. GammaShader hooks Skia's `SkRuntimeEffect` into SurfaceFlinger's RenderEngine so everything on screen gets the same look.

- **Added - CRT-Simple** Skia filter (with optional blur and a WIP border-blur effect).
- **Added - LCD3x** pixel-grid shader.
- **Added - Dedicated ShaderControl app and GammaShader QS tile** for picking and tuning effects.
- **Changed - Multiple passes of GPU-cost optimisations;** CRT-Simple decoupled from the old BFI+CTM coupling so shaders and BFI can be enabled independently.

</details>

<details>
<summary>New: GammaBFI - Black Frame Insertion for motion clarity</summary>

> **Why this matters:** LCD sample-and-hold blur is brutal on fast-scrolling retro games. BFI inserts black frames between rendered frames so moving pixels look sharp, at the cost of some brightness. GammaBFI implements it two ways so it works everywhere, and pairs with a hard 120 Hz lock so the display never drops to 60 Hz and breaks the effect.

- **Added - Present-aligned BFI (CTM mode, default)** via per-frame HWC Color Transform blackout.
- **Added - RenderEngine fallback (RE mode)** via Skia black-replace for HWCs that dislike CTM.
- **Added - Global 120 Hz refresh lock** (`persist.gammaos.refresh.lock=1`) that ignores per-layer `setFrameRate()` votes, pins min=max=highest Hz in the DisplayModeDirector, and no-ops the idle/kernel refresh-rate timers. Apps and animations can no longer drag the panel down to 60.
- **Added - Cadence presets** (`persist.gammaos.bfi.preset = 120:60 | 180:60 | 240:120 | 240:60`) and arbitrary insertion patterns via `persist.gammaos.bfi.pattern`, with `persist.gammaos.bfi.debug` for diagnostics.
- **Added - Polarity-change scheduling** to avoid long-term panel burn-in; **`persist.gammaos.bfi.black_floor 0.01`** for vendors that can't drive literal-zero blacks.
- **Added - Global BFI QS tile** and **Global Refresh Rate QS tile.**

### Fixed
- BFI no longer flickers when a background blur is active (dialogs, wallpaper picker).
- Screen no longer goes permanently black on disable - clean fallback to the last content frame.
- Hardened BFI behaviour across SystemUI dialogs and overlays, including polarity-change flutter reduction.
- VSync enforcement regressions across non-BFI builds guarded behind additional `persist.gammaos.*` props so default behaviour is unchanged.

</details>

<details>
<summary>New: GammaRGB - in-process LED colour sync</summary>

> **Why this matters:** devices with RGB LEDs (analog sticks, case accents) look way better when the LEDs sample on-screen colour live. The old version was an out-of-tree C binary that drifted from Android's brightness slider and raced the GPU. The rewrite runs inside SurfaceFlinger and just works.

- **Added - `GammaRgbSampler` ported into frameworks** under SurfaceFlinger, replacing the standalone C sampler with an in-process implementation hooked directly into composition.
- **Added - Manual colour mode + split left/right colour support.**
- **Added - Fade transitions** between sampled RGB values (smooths stepping at lower sample rates).
- **Added - Brightness sync** via the user brightness prop instead of sysfs, so LED intensity tracks the Android brightness slider precisely.
- **Added - Persistent primary hex colour** so your last manual colour survives reboot.
- **Added - Dedicated JoystickLedPicker app** (`com.gammaos.joystickled`) with a colour-wheel UI and custom-effects support.
- **Added - GammaRGB QS tile** alongside Immersive Mode, External Docking, External Mirror, and External Resize tiles.
- **Changed - Sampler pauses while the device is asleep or otherwise off**, saving power and avoiding spurious LED flashes. PowerManagerService gained additional screen-state checks.

</details>

<details>
<summary>New: GammaEQ - system-wide audio EQ</summary>

> **Why this matters:** built-in Android audio is flat and no emulator ships its own EQ. GammaEQ hooks in near the fast mixer so every output - games, emulators, music, even UI - gets the same curve.

- **Added - In-process audio EQ** near the fast mixer (FastMixer + Threads + AudioPolicyManager). Applied to all audio output, not just media.
- **Added - Runtime gate** via `persist.sys.gammaeq.enable`.
- **Added - GammaEQ settings app** (`com.gammaos.gammaeq`) with 10-band UI and a bundled preview track, plus a QS tile.

</details>

<details>
<summary>New: Taskbar &amp; Trebuchet overhaul for handheld navigation</summary>

> **Why this matters:** Android's stock 3-button nav bar is tiny, hard to hit, and wastes screen space on handhelds. Repurposing the Taskbar as the nav surface gives you bigger targets, an app-drawer icon, and consistent UX on secondary displays.

- **Added - Taskbar drives 3-button navigation system-wide** (NavigationBarControllerImpl + TaskbarActivityContext wired together). Taskbar also runs on secondary displays.
- **Added - Reworked taskbar layout** for handhelds: hotseat icons removed, all-apps icon moved to the left, nav buttons centred, taskbar height reduced, transient/auto-hide disabled.
- **Changed - Touch above the taskbar captured correctly** (no more dead-zone touches leaking past it); Trebuchet logging trimmed.

### Fixed
- App launches from the taskbar no longer fail.
- Quickstep overview no longer overlaps the nav bar.
- Split-screen transitions from Quickstep no longer hang.
- Crash when switching between gesture and 3-button nav on dual-taskbar devices.
- Tablet-UI detection regression on wide panels.

</details>

<details>
<summary>New: Immersive Mode, Forced Landscape, Orientation &amp; Platform</summary>

- **Added - Immersive Mode (`persist.gammaos.immersive`)** with full-screen UX across SystemUI (DisplayPolicy + InsetsPolicy + NotificationPanelViewController + QuickSettingsController + ShadeControllerImpl) plus a dedicated QS tile.
- **Added - DC Dimming emulation** via DisplayPowerController's modulated brightness curve, with Settings + QS tile entry.
- **Added - Ultra Powersave** mode in PowerManagerService.
- **Added - Forced landscape when auto-rotate is off**, with square-panel handling: natural orientation preserved and immediate 90°/270° flips blocked via a short grace window while sensor autorotation still works.
- **Added - Sensor + touch orientation decoupled from device tree** via runtime props.
- **Added - ANR disabled** (AppNotRespondingDialog / AnrController / AnrHelper / StackTracesDumpHelper / ActivityManagerService) so the system never interrupts gaming with "app not responding" prompts.
- **Added - "Stop random wakes" guard** in PowerManagerService.
- **Added - Delay before entering deep sleep** (audio-aware entry via FastMixer).
- **Added - A14 port of GammaOS button behaviour** into `PhoneWindowManager`: BACK + VOLUME UP/DOWN for stepped screen brightness, RetroArch override (`persist.gammaos.retroarchoverride.backbutton`) turning short BACK into F1, long BACK into ESC, and BACK + any physical key into `BTN_SELECT` via `sendevent`.
- **Changed - RetroArch** updated; hotkey combos no longer stick with the back-button override enabled.

</details>

<details>
<summary>New: HDMI, external display &amp; audio routing</summary>

- **Added - AudioDeviceBroker priority order:** SCO / LE / HearingAid (comm paths) → BT A2DP → wired headset/headphones/line → USB headset/device, with HDMI slotting correctly instead of stealing the speaker path.
- **Added - Allwinner HDMI audio workaround;** HDMI-specific logic gated to non-Unisoc chipsets after an Allwinner-vs-Unisoc regression.
- **Added - Optionally forced GPU composition** while an external physical display is connected (two rounds keyed off vendor behaviour).
- **Added - External monitor options** to resize the external display and turn off the primary built-in display.

### Fixed
- Display mirroring no longer fails to show on external displays.
- Mirror aspect ratio now correct.
- HDMI audio switching lag on disconnect reduced.
- AudioDeviceInventory consistency fix so HDMI detection no longer overrides the speaker path.

</details>

<details>
<summary>New: Storage, Telephony, SetupWizard, SystemUI assets</summary>

- **Added - Stable UUID for external storage** (PublicVolume/PrivateVolume/VolumeBase + init.rc bootstrap), so app data tied to an SD card survives remount.
- **Changed - Scoped storage further relaxed;** input-device wake disabled in the same pass; a narrower file-access relaxation after reverting the earlier, more aggressive patch.
- **Changed - Telephony support removed** (generic_system.mk / handheld_system.mk / telephony_*.mk / no_telephony.xml SystemConfig + PHH Treble + framework/SystemUI resource tweaks). Handhelds don't need a dialer or SMS.
- **Changed - SetupWizard fully rebranded** for GammaOS (new logo, reworked welcome/settings layouts, rewritten Lineage + user-mode scripts, updated TV layout, substantial changes to BaseSetupWizardActivity and LineageSettingsActivity).
- **Added - Ported A13 QS tiles:** ABXY, AnalogAxis/Calibration/Deadzone/Sensitivity, DC Dimming, Deep Sleep, Dpad/Analog Toggle, Fan, GammaRGB, Mapping Editor, Performance.
- **Added - USB QS tile for AYANEO**; removed XBOX controller `.kl` in favour of the new remapping stack.
- **Added - GammaOS Global Actions / Power menu:** live memory/CPU/battery header, forced white tint for legacy global-actions icons, kill-foreground/kill-background/kill-all and Home shortcuts, Home key action added alongside Kill App in LineageParts.
- **Added - SurfaceFlinger background-blur** enabled by default; Berry Black theme on by default; reduced dialog/button corner radii; letterbox blur/dark scrim adjusted.
- **Added - LineageParts saturation slider** with live SurfaceFlinger integration and a rainbow preview bar; TwoStatePreference migration; recycler padding for DPAD focus; Trust onboarding removed.
- **Fixed - LegacyGlobalActions CPU usage calculation** now aggregates `/proc/stat`'s `cpu` line (iowait treated as idle), delta-based with priming, EMA smoothing α=0.3, 500 ms poll.
- **Added - Defaults changed:** dark/night mode on, freeform/multi-window on, seamless rotation on, accelerated colour transforms on; strong-auth-on-boot, safe media volume, AOD, pickup gestures, QR lockscreen shortcut, and Safety Center all off.

### Fixed
- Immersive mode + QS shade closing early.
- Presentation on secondary displays.
- Secondary-panel sleep.
- Crash when switching nav modes with dual taskbar.
- VSync enforcement regressions (guarded behind props for per-device compatibility).
- Random wakes stopped.
- Storage access regression on some MTK devices.
- `LegacyGlobalActions` UI fixes, QS updates, WM rotation updates.

</details>

---

## v1.1 series (August-November 2025)

Point releases for **Anbernic T618** (RG405M / RG405V / RG505), a **GameMT E6 MAX** re-release, the **Anbernic RG DS preview**, and **Mangmi Air X**. These builds brought the A14 / LineageOS 21 port online on a wider device set while the v1.2 feature rollout was in progress.

<details>
<summary>Highlights</summary>

- **A14 port of GammaOS key customisations** (`PhoneWindowManager`, SetupWizard, Settings, custom system props, SELinux domains) from the A13 codebase.
- Port of **button remap / analog calibration / layout persistence** stack from A13.
- Early **Taskbar-driven 3-button navigation** migration.
- Initial **immersive-mode** and **forced-landscape** experimentation.
- **Vendor quirk fixes** for Allwinner, MediaTek and Unisoc targets (HDMI audio, storage, rotation).
- **GNext branding** added (boot logo, default wallpapers, GammaOS assets).
- **GammaEQ** initial integration (refined and gated in v1.2).
- **Relaxed scoped storage + stable external-storage UUID.**

</details>

---

## v1.0.0 - Initial release

<details>
<summary>Core System</summary>

- **Android 13 / LineageOS 20 Base**: A clean, debloated build for snappy performance and minimal bloat.  
- **Google Services & Lite Option**: Full Google Play Store support in standard builds, or choose "Lite" to forgo Google apps and maximize performance.  
- **Aurora Store**: Seamlessly sideload apps without needing a Google account.

</details>

<details>
<summary>User Interface & Navigation</summary>

- **Daijisho Launcher**: Pre-configured for RetroArch (GB, GBC, GBA, NES, SNES, Genesis, PSX). (BIOS files must be supplied by the user.)  
- **App Drawer in Navigation Bar**: Instantly access any installed app from the nav bar, no more returning to home to switch apps.  
- **Screen Rotation Controls**: Enforce landscape mode when rotation is disabled, ensuring your games and apps stay in the correct orientation.

</details>

<details>
<summary>Input & Controls</summary>

- **Universal Button Remapping**: Remap any physical button to any other key or button input, giving you total flexibility over your gamepad layout.  
- **Analog Stick Calibration**: Fine-tune stick behavior by adjusting range and deadzone settings for tighter, more precise controls.  
- **L2/R2 Fixes**: Corrected L2 and R2 button behavior to ensure compatibility in games and apps.  
- **Layout Persistence**: Once you choose a button layout (XBOX, NS, etc.), it remains across reboots, no reconfiguration required.

</details>

<details>
<summary>Display & Lighting</summary>

- **DC Dimming Emulation**: Reduce PWM flicker on devices that exhibit it, making long play sessions easier on the eyes.  
- **GammaRGB LED Sync**: For supported devices, mirror on-screen colors to RGB LEDs on the analog sticks and synchronize LED brightness with screen brightness.  
- **60 Hz Refresh Rate & Oversharpening Fixes**: Smooth display performance with corrected refresh and oversharpening issues.

</details>

<details>
<summary>Performance & Power</summary>

- **Performance Governors**: CPU, GPU, and memory tuned to performance profiles for extra speed when you need it.  
- **Quick Settings Tiles**: One-tap toggles for performance modes, analog sensitivity adjustments, ABXY remapping, axis inversion, and D-pad/analog swaps, and much more.  
- **Deep Sleep Mode**: Force-freeze background apps via cgroup modifications to prevent emulators or other apps from running unnecessarily (use with caution, some apps may break).

</details>

<details>
<summary>Root & Modding</summary>

- **Magisk Root**: Pre-installed root access with Magisk, ready for modules, custom ROM tweaks, or system modifications.

</details>

<details>
<summary>Storage & Security</summary>

- **Relaxed Scoped Storage**: Loosened security requirements so apps can freely access files without being blocked, making file management and emulator setups simpler.

</details>
