# Changelog

All versions for foobar2000, Winamp / WACUP and AIMP.

## 1.4.0

* **foobar2000 for Mac:** the same component now also runs on macOS (Apple silicon and Intel) with all modes and features; picture and CRT filter are drawn on the GPU (Metal).
* **GPU drawing on Windows:** picture, scaling and CRT filter now run on Direct3D 11 (*Preferences*: switch back to CPU / GDI for old graphics drivers).
* **Realistic CRT filter:** beam, phosphor mask, afterglow and glow in the glass; TV with PAL or NTSC composite colour; curved glass, rounded corners, vignette and convergence; new device *Studio* (aperture grille). Strength and geometry are adjustable.
* **Desktop mode** (right-click menu): the visualisation runs behind your desktop icons; a click into the panel brings it back.
* **Background / Transparency:** dark parts or only black of the picture can let the layout behind the panel show through, with adjustable opacity.
* **New tape deck "80s Rotating":** an auto-reverse deck which does NOT change the rotation direction but its holder turns the cassette over – Reverse continues on the opposite spot of the other side. Play an Album and press Reverse to check it out. Additional functions: Cue, Memory, Auto Reverse modes and three finishes.
* **Tape decks reworked from photos:** the 80s Jumbo ghetto blaster in mirror chrome with new finishes (Neon, Cyberpunk, Walnut), new finishes for the 70s deck (Black, Gold), the 90s three-head deck (Silver) and the studio deck (Black/Gold), and many details of the 90s three-head deck and its display.
* **Cassettes:** new Album Art scheme *Painted* (window and reel holes painted with the cover); before anything plays, the cassette of the selected track is shown; a blank side B is marked; tracks without album tag only form a mix tape with each other.
* **Cthugha98:** the 3dfx view can be drawn in full detail on the GPU.
* **Atari Video Music:** can fill the whole panel.
* Smoother: frames are shown immediately (large panels no longer stutter when the cassette turns), and the volume knob reacts at once in fullscreen.

## 1.3.2 (AIMP only)

* AIMP 6: with the visualisation in its own window, clicks in the main window or in dialogs (e.g. the DSP Manager) that lie over or next to the visualisation no longer go to Fomalhaut – buttons and resizing work again.

## 1.3.1

* Compact Cassette: titles in Chinese, Japanese, Korean, Cyrillic, Greek and other scripts now appear on the cassette label – characters missing from the built-in fonts are taken from the system fonts.
* AIMP: clicks in the playlist no longer change the cassette, menus over the visualisation can be chosen again, and no cassette is drawn partly transparent any more. Also tested with new AIMP 6 beta, now also 64-bit.
* Atari Video Music: when the device changes its setting itself (next / previous effect, effect changes, presets), the front panel and the preferences now show the new setting
* 70s three-head deck: the needles of the peak meters keep their length at every deflection, like on the original.

## 1.3.0

* New mode: **Compact Cassette** – your playlist becomes a running cassette: the tracks of the album are laid out on sides A and B of a C46 … C120, the reels turn with real tape physics, the counter runs and the cassette is turned over at the end of side A
  * Blank cassettes: 21 types from the 70s to the 90s in ten colours each, that makes a total of 210 different cassettes (Space: next type, P: colours).
  * Bought cassettes printed from the album cover: Album Print, Album Tracklist, Album Tint and Album Art – with artist, album, year and the titles of the side
  * Seven working tape decks (W: next deck, F: finish, F2: what it can do): a 70s three-head deck, an 80s studio deck with real-time counter, locator and loop, an 80s ghetto blaster, an 80s East German radio recorder, a 90s closed-loop deck and a 90s three-head deck in black or gold. Play, pause, stop, rewind and fast forward control the player; volume and balance knobs follow it; counters, memories and switches work like on the real devices
  * *Preferences → Mode options → Tape*: cassette, colours, deck, how the sides are filled and the colour of digital counters
* New: **AIMP** – all modes as a visualisation plug-in for AIMP 5 (64-bit and 32-bit), already running with the AIMP 6 beta, with settings pages in AIMP's preferences (light or dark like the skin), Fomalhaut commands as AIMP hotkeys, mouse control of the control bar and the tape decks, and album art for the bought cassettes
* Album art for the cassettes: foobar2000 uses its album art settings (embedded and external); Winamp / WACUP read cover.jpg, folder.jpg … next to the track
* Keys: Shift + letter steps backwards in all modes; F1 now lists the keys of the running mode, F2 describes the scene
* Right-click menu: the parts of the scene (flame, wave, display …, in Tape: deck, finish, counter) can be changed directly from the menu
* Credits: new section for the Compact Cassette – in memory of Lou Ottens (1926–2021)

## 1.2.0

* New mode: **Tracker** – displays the UI of 18 classic music trackers from the Amiga, DOS, Windows, C64, and CPC (ranging from Ultimate Soundtracker to Arkos Tracker 3) to life, playing along with your music: patterns, VU meters, scopes, and song titles
  * Press P to switch colour schemes and D to change the view. Adjust tempo and order under Preferences → Mode options
* New mode: **VSG+ DOS** – Neven Pintaric's VSG 1.0 VGA, expanded to 20 effects (10 brand new) and 16 palettes (15 brand new)
* New mode: **Credits** – rolls the credits for all modes, with each section running its respective mode in the background
* New: **Control bar** – hover the mouse at the top of the panel for quick access to mode, previous / next, lock, palette, presets, CRT filter, fullscreen, and preferences (plus flame, wave, display, etc. in the Cthugha modes)
* New: **Screenshot** in the right-click menu and control bar – grabs a clean PNG in the exact panel size without menus or bars; saves numbered files to your last folder, or via "Save screenshot as..."
* Palettes: pick directly from the list in the right-click menu or control bar; Shift+P steps back in any mode; nine colour scales for Atari Video Music
* Presets: set a custom share (0–100 %) and list order for transitions; export and import as plain text; double-click a preset in the preferences to preview it; up to 512 presets
* Reorganised preferences: neatly split into Fomalhaut, Modes, Mode options, Atari Video Music, and Presets, plus a tidier right-click menu
* New "Click changes effect" option; clicking an inactive panel now just focuses it first; Backspace = previous effect, N = effect names
* Sharper, smoother image scaling across all panel sizes
* If an effect hiccups, it no longer halts the visualisation – Fomalhaut simply restarts the mode
* "Lock effects" is now remembered per panel (layout; Winamp / WACUP: INI) and stays active across restarts
* Winamp / WACUP: now caught up with the foobar2000 version, including all features above
* Fixed: the visualisation no longer stalls in WACUP while viewing the key help (F1)
* Fixed: pausing no longer leaves Tracker patterns scrolling (Winamp / WACUP) or jittering between two rows – they now freeze cleanly on the exact row where you paused
* R.I.P. Patrick Stewart

## 1.1.0

* New: **Winamp and WACUP** – all modes as a visualisation plug-in
* New mode: **Atari Video Music C240** (1977) – a simulation of the device's circuit: diamonds, holes and rings in
  the colours of the music, shown on a TV picture
  * Move the mouse to the bottom of the picture: the front panel slides in – press its buttons and turn its knobs as
    on the device
  * The same controls are in the right-click menu and on the new preferences page "Atari Video Music"
* New: **CRT filter** for every mode – RGB monitor or TV, set per mode in the right-click menu ("CRT filter (this
  mode)") or under Preferences → Fomalhaut → Modes
* The preferences page "Effect changes" is now called "Modes" and also holds the CRT filter
* Smoother drawing in large panels and in fullscreen
* Fixed: a help text on the effect changes page was cut off

## 1.0.0 – first release

* **Cthugha 5.3 DOS** (320 × 200) with all extras: palettes, pictures, translation tables
* **Cthugha98** (640 × 480) with its particle scenes and the optional 3dfx 3D view
* **Cthugha-L** (Linux), adapts to the panel size, with its 3D displays
* **Cthugha-4-Winamp** (640 × 480): beat-driven effects, 3D title intro, song title text
* **Mix**: all modes in turn, with a short fade
* Effect changes per mode: as in the original, after a number of beats, every few seconds, and optionally on each new song
* Presets, the original Cthugha keys, song title overlay in the VGA font, fullscreen on one or more monitors
