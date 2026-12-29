# Making changes

Listening Tree is Audacity plus a list of changes. There are three places a
change can live, from most to least separate from Audacity's own code:

1. **A feature** in `features/`: new code in its own module. Best for new
   functionality (custom recording tools, new windows, new effects). You can
   switch a feature off without touching anything else.
2. **Listening Tree's core** in `core/` and `cmake/`: code that replaces or
   extends a specific part of Audacity (today: the updater and the app's
   identity), wired in by a small patch.
3. **A patch** in `patches/`: a direct edit to Audacity's files. Needed when
   existing behaviour has to change. Keep patches small and focused so they
   carry over to newer Audacity releases easily.

## Where the code is

`scripts/prepare-source.sh` (also run by every `scripts/build.sh`) creates
`work/audacity`:

```
work/audacity            Audacity at the pinned release, as a git repository
  ├─ tag lt-upstream     the untouched release
  ├─ tag lt-base         + the branding overlay (icon, splash, About banner)
  └─ branch listening-tree, one commit per file in patches/audacity/
work/audacity/muse       the MuseScore framework Audacity is built on (its own git repository)
  └─ branch listening-tree, one commit per file in patches/muse/
```

Audacity 4 is organized into modules under `work/audacity/src/`: `record`,
`playback`, `trackedit`, `projectscene` (the track view), `effects`,
`importexport`, `appshell` (windows and menus), `preferences` and so on. Most
of the audio engine still comes from Audacity 3 under `work/audacity/au3/`.
QML files (`*.qml`) describe the user interface; C++ does the work.

## Changing Audacity's code (a patch)

```sh
scripts/prepare-source.sh                 # make sure work/audacity matches patches/
# edit files in work/audacity …
scripts/build.sh && scripts/run.sh        # try it
git -C work/audacity add -A
git -C work/audacity commit -m "Listening Tree: what this change does"
scripts/save-patches.sh                   # writes patches/audacity/NNNN-*.patch
git add patches && git commit -m "…"      # commit the patch in this repository
```

- Files under `work/audacity/muse/` belong to the framework repository: commit
  them with `git -C work/audacity/muse …`; they are saved to `patches/muse/`.
- To change an existing patch rather than add one, amend or fix up the commit
  in `work/audacity` (for example `git -C work/audacity rebase -i lt-base`),
  then run `scripts/save-patches.sh` again. The `patches/` folders are always
  rewritten to match the commits exactly.
- `prepare-source.sh` will not discard edits that are not saved as patches
  yet. `--force` does discard them.
- Don't edit the branding files in `work/audacity` directly; change
  `branding/make-branding.py`, run it, and commit `branding/`.

## Adding a feature

1. Copy `features/_template` to `features/<your-feature>` and rename the
   target, class and namespace in its `feature.cmake`, `CMakeLists.txt` and
   source files.
2. Add the folder name to `features/enabled.txt`.
3. `scripts/build.sh` builds it and the app creates the module at startup.
   Check the terminal output of `scripts/run.sh` for the template's
   "feature loaded" log line to confirm it's wired in.

A feature module is the same kind of module as Audacity's own (`src/record`,
`src/playback` …), so it can use their services. For example, the recording
service is `au::record::IRecordController` (in `src/record/`). Look at how an
existing module gets things (`muse::GlobalInject<…>` / `muse::ContextInject<…>`) and
registers actions, menus and QML pages, and do the same.

To leave a feature out, delete or comment out its line in `enabled.txt`
(its code stays). To remove it for good, delete its folder too.

## When a patch does not apply

This happens when Audacity changed the same lines, usually after moving to a
newer Audacity (`scripts/upgrade-audacity.sh`). `prepare-source.sh` stops with
git's message and leaves the half-applied patch in `work/audacity`:

```sh
git -C work/audacity status               # files with conflicts are listed
# open them, keep the intended change, remove the <<<<<<< ======= >>>>>>> markers
git -C work/audacity add -A
git -C work/audacity am --continue        # applies the remaining patches
scripts/save-patches.sh                   # saves the updated patches
```

(For a patch in `patches/muse/`, use `git -C work/audacity/muse …`.) To give up
on a patch instead: `git -C work/audacity am --skip`, then save.

## Default keyboard shortcuts

The default shortcuts are listed in `work/audacity/src/app/configs/data/shortcuts.xml`
(one `<SC>` entry per command; `Ctrl` there means ⌘ on a Mac). Listening Tree's
changes to it are in `patches/audacity/0006-Listening-Tree-default-keyboard-shortcuts.patch`
(H for Rewind to start came later, in 0020);
edit the file in `work/audacity`, commit, and run `scripts/save-patches.sh` as for
any patch. When a key is used by two commands, the one whose context is more
specific wins (a key for "project focused" beats one for "any"), so give a key
to only one command per context. Users can still change every shortcut in
Preferences › Shortcuts; their changes are stored separately and win over the defaults.

## How the app starts

Listening Tree always opens on a project, ready to record. There is no welcome
dialog, no first-launch setup (theme, clip style and layout keep their defaults and
can be changed in Preferences) and no Home page with its project list: open
projects with **File › Open** or **File › Open recent**. The code is in
`patches/audacity/0007-Listening-Tree-open-straight-into-a-new-project-with.patch`:

- `src/appshell/internal/startupscenario.cpp` decides what happens at launch:
  a new, empty project unless the app was opened with a file, or it offers to
  restore projects after a crash.
- `src/project/internal/projectactionscontroller.cpp` keeps a project in the
  window: **File › Close** and failed or cancelled opens carry on in a new, empty
  project. A new project nobody has touched (no tracks, never saved) is closed
  without asking to save, and opening a project or file replaces it instead of
  opening a second window.
- The Home and Project tabs only appear in developer mode, next to DevTools.

## Recording, toolbar and format defaults

Each is its own patch in `patches/audacity/`, so it can be changed or dropped alone:

| Patch | What it does | Where |
|---|---|---|
| `0008-…device-dropdowns…` | **Input** and **Output** dropdowns in the playback toolbar, where the snap control was (snap is no longer shown there, even in a saved toolbar layout) | `src/projectscene/view/toolbars/audiodevicetoolbaritem.*`, `playbacktoolbarmodel.cpp`, `projectsceneuiactions.cpp` (default layout), `PlaybackToolBar.qml` |
| `0009-…lined-track-area…` | The lined canvas behind the tracks ends at the last track | `TracksItemsView.qml` |
| `0010-…File-menu…` | **Check for updates…** in the File menu instead of Help (muse `0003` renames it) | `appmenumodel.cpp` |
| `0011-…continues-the-last-take` | Pressing Record again records on the same track(s) as the last take (0017 later made this independent of where the playhead is) | `src/record/internal/recordcontroller.cpp` (`continueOnLastTakeTracks`) |
| `0012-…format…WAV…` | When a Fractal FM3 (preferred) or Neural DSP Nano Cortex is connected, new projects default to 48 kHz, 24-bit, the format both run at. The rate is not probed: on macOS every rate opens (CoreAudio converts), so "highest supported" was 384 kHz, which 0.5.0–0.10.0 used by mistake. The remembered export rate is reset to "follow the audio" once (`importexport/listeningTreeExportRateReset`). Applied once per device, so a later choice in Preferences sticks. Exports default to WAV, 24-bit PCM (switched once on existing installs) | `src/au3audio/internal/au3audiodrivercontroller.cpp` (`applyPreferredDeviceDefaults`), `src/importexport/export/internal/exportconfiguration.cpp`, `au3/modules/import-export/mod-pcm/ExportPCM.cpp` |

| `0013-…no-top-toolbar-line-no-tracks-panel` | No top toolbar line (Audio setup, Share audio, Get effects, Workspace, Undo/Redo), no window toolbar row (it held the Home/Project tabs, so developer builds lose them too), and no tracks panel on the left (track names, mute/solo, volume, pan, realtime effects, Add track) | `ProjectPage.qml` (`mainToolBars`, `panels`), `WindowContent.qml` (`toolBars`) |
| `0014-…come-to-the-front-after-an-update` | The first start of a new version, or a start by the updater (marker file `update/relaunched-after-update` in the app data folder, written by `install-update.sh`), raises and activates the window; macOS otherwise leaves an app opened from a background script behind other windows | `src/appshell/internal/startupscenario.cpp` (`bringToFrontIfReopenedByUpdater`) |
| `0015-…no-grid-lines-behind-the-tracks` | The track area is a plain background without the timeline grid lines, still only as tall as the tracks | `TracksItemsView.qml` (the `Rectangle` that replaced `GridLines`) |
| `0016-…larger-waveforms-by-default` | New audio tracks fill the visible track area (at least 240 px; upstream 116), and each track's vertical zoom fits its loudest peak, live while recording, after each take, and when a project is opened or audio is imported or edited louder. The scroll room below the last track only appears once the tracks overflow the view. Tracks set to a dB scale on the vertical ruler are left alone | `src/projectscene/internal/projectviewstate.cpp` (`newAudioTrackHeight`, `fitVerticalZoomToAudio`), `src/projectscene/view/timeline/timelinecontext.cpp` (reports the view height), `TracksItemsView.qml` (`tracksContentHeight`) |
| `0017-…recording-starts-at-the-beginning-or-…` | Recording starts at 0 in an empty project, otherwise right after the end of the existing audio, never at the playhead; the last take's tracks are used whatever is selected. Lead-in (punch-in) recording keeps its own start time | `src/record/internal/au3/au3record.cpp` (`Au3Record::start`), `src/record/internal/recordcontroller.cpp` |
| `0018-…Export-goes-straight-to-the-computer` | Export opens the export dialog right away, without asking "How would you like to export?" (computer or audio.com) | `src/project/internal/projectactionscontroller.cpp` (`exportAudio`) |
| `0019-…no-audio.com-cloud-features` | No audio.com: the service reports itself unavailable (`Au3AudioComService::enabled()` is false), so upstream hides sharing, cloud saving and cloud projects. Also: File menu without Save to cloud / Update cloud audio preview / Share audio; those and the other cloud actions are `CTX_DISABLED` (off, and out of Preferences › Shortcuts); saving never asks computer or cloud; no Export preferences page (it only held those two questions); the app no longer claims `audacity://` links. The cloud module is still compiled (`AU_BUILD_CLOUD_AUDIOCOM=OFF` isn't a well-trodden build in 4.0.2: the app still adds muse's real cloud module header and saving still asks computer-or-cloud), just switched off | `src/au3cloud/internal/au3audiocomservice.cpp`, `appmenumodel.cpp`, `src/project/internal/projectuiactions.cpp`, `src/au3cloud/internal/clouduiactions.cpp`, `src/project/internal/opensaveprojectscenario.cpp` (`saveLocationType`), `preferencesmodel.cpp`, `buildscripts/packaging/MacOS/MacOSXBundleInfo.plist.in` |
| `0020-…H-goes-to-the-start` | H is a second key for Rewind to start (Home), and going to the start now also works during playback: it jumps back and keeps playing | `src/app/configs/data/shortcuts.xml`, `src/playback/internal/playbackcontroller.cpp` (`rewindToStartAction`, `canReceiveAction`) |
| `0021-…classic-toolbar-like-Audacity-3` | The toolbar is laid out like Audacity 3's: a recording meter row and a playback meter row (L/R bars, dB scale, level slider; the mic button holds input monitoring and "Show mic metering when not recording"), large Pause/Play/Stop/Skip/Record/Loop buttons, the selection's start and end (the gear switches the second to the length), a large playback time, and Host / recording device / recording channels / playback device dropdowns. The recording meter listens to the input all the time. No playback meter side panel and no status bar (its selection display moved into the toolbar). `PlaybackToolBarModel.classicLayout` gives the toolbar a fixed item set, so customizing the old toolbar doesn't affect it | `ClassicToolBar.qml`, `toolbars/internal/ClassicMeter.qml`, `ProjectPage.qml`, `playbacktoolbarmodel.cpp` (`CLASSIC_LAYOUT_ITEMS`), `audiodevicetoolbaritem.cpp` (Host, Channels) |
| `0022-…record-from-any-channels-of-the-input` | Any channels of a multi-channel input can be recorded, not only the first ones: the toolbar's channel dropdown lists each channel (mono), each pair 1–2, 3–4, … (stereo) and all channels. A new setting `AudioIO/RecordChannelOffset` (first channel, 0-based; `AudioConfiguration::inputChannelOffset`, changes reported as the InputChannels field) is applied on macOS as a CoreAudio channel map when the capture stream opens. Choosing only a channel count (Preferences) starts at channel 1 again | `au3/libraries/au3-audio-io/AudioIO.cpp` (`StartPortAudioStream`), `AudioIOBase.cpp` (`AudioIORecordChannelOffset`), `au3audiodrivercontroller.cpp`, `audioconfigurationtypes.h`, `playbackcontroller.cpp` (`first_channel`), `audiodevicetoolbaritem.cpp` (`rebuildChannels`) |
| `0023-…recording-and-playback-levels-start-at-full` | Every launch sets the recording level and the playback level to full (linear 1.0, the sliders' 0 dB maximum), right after the audio driver is set up. The engine remembers the recording level the toolbar shows, and a recording device picked up later (chosen, or plugged in) whose level the app can control is set to it, so the hardware level never differs from the slider | `src/au3audio/au3audiomodule.cpp` (`onInit`), `src/au3audio/internal/au3audioengine.cpp/.h` (`handleDeviceChange`, `m_inputVolume`) |
| `0024-…hover-line-over-the-tracks` | The line that follows the mouse in the time ruler (`lineCursor`) carries on down through the tracks (`hoverCursorLine`, same x and colour) while a `HoverHandler` on the whole view says the mouse is over the ruler or the tracks. Every mouse move there, over clips too, already goes through `timeline.updateCursorPosition` | `src/projectscene/qml/Audacity/ProjectScene/tracksitemsview/TracksItemsView.qml` |
| `0025-…Selection-without-the-gear-no-large-playback-time` | The classic toolbar's Selection shows start and end only (no gear switching the second time to the length), and the large playback time to its right is gone. `playback-time` is still in `CLASSIC_LAYOUT_ITEMS` but unused | `src/projectscene/qml/Audacity/ProjectScene/toolbars/ClassicToolBar.qml` |
| `0026-…no-Record-Tracks-Generate-Analyze-Tools-Help-menu` | The menu bar is File, Edit, Select, View, Effect. The removed menus' commands keep their shortcuts (macOS shortcuts are QML `Shortcut`s from the shortcuts register, not menu key equivalents). About (`AboutRole`) moved to the Edit menu so macOS still shows it in the app menu. `refillMenu()` skips menus that aren't in the bar when effects or extensions change | `src/appshell/qml/Audacity/AppShell/appmenumodel.cpp/.h` |
| `0027-…the-toolbar-is-fixed-in-place` | The playback `DockToolBar` is `floatable: false`: no grip (`IconCode.TOOLBAR_GRIP`, the six dots), so it can't be dragged, moved or undocked, and its contents start at the left edge. A saved layout with it floating counts as corrupted and is reset (`DockWindow::checkLayoutIsCorrupted`) | `src/appshell/qml/Audacity/AppShell/ProjectPage/ProjectPage.qml` |
| `0028-…Selection-start-and-end-side-by-side` | The two selection times sit in a `Row` at normal size instead of a `Column` scaled to 0.82. The transport row's height stays 48 px, so the toolbar's `thickness` (164) is unchanged | `src/projectscene/qml/Audacity/ProjectScene/toolbars/ClassicToolBar.qml` |
| `0029-…no-notices-when-the-audio-devices-change` | `PlaybackController::init` no longer subscribes to `usedOutputDeviceChanged` / `usedInputDeviceChanged` to show the "Playback device changed" / "Recording device changed" toasts. The signals still fire for everything else that listens to them | `src/playback/internal/playbackcontroller.cpp` |
| `0030-…N-opens-a-new-window` | `N` is a second key for `file-new` (⌘N stays). With a project open, which is always the case, `ProjectActionsController::newProject` opens a new window (`--session-type start-with-new`) | `src/app/configs/data/shortcuts.xml` |
| `0031-…resize-a-track-from-its-bottom-edge` | The track's bottom-edge grab zone (`dragArea`) is 8 px instead of 4, hover-enabled, shows a 2 px accent line on hover or drag, and works from the press point (`pressY`). It calls `TrackViewStateModel.changeTrackHeight`, which saves the height in `TrackHeightAttachment` | `src/projectscene/qml/Audacity/ProjectScene/tracksitemsview/TrackItemsContainer.qml` |
| `0032-…colour-highlights-M` | Colour highlights. `au3::TrackHighlightsAttachment` keeps a track's highlights `{start, end, color}` and saves them as the `lt_highlights` attribute (`start:end:color;…`, C locale); `CopyTo` puts them in the undo history. `HighlightController` (action `lt-highlight`, key M) asks the view for the colour picker when part of a track is selected, and `applyColor()` highlights the selection on each selected track, trimming overlapped highlights, in one history state. `TrackHighlightsModel` (per track) lists them, reloads on `historyChanged`, and changes or removes one. The QML draws them at 38% over the clips, each with a tab that opens colour squares and ✕ | `src/projectscene/internal/au3/trackhighlightsattachment.cpp/.h`, `src/projectscene/view/tracksitemsview/highlightcontroller.cpp/.h`, `src/projectscene/view/tracksitemsview/trackhighlightsmodel.cpp/.h`, `TrackItemsContainer.qml`, `TracksItemsView.qml`, `projectsceneuiactions.cpp`, `projectscenemodule.cpp`, `src/projectscene/CMakeLists.txt`, `shortcuts.xml` |
| `0033-…a-dragged-track-height-stays` | `ProjectViewState::changeTrackHeight` (the bottom-edge drag) saves the new height of an audio track in the shared setting `projectscene/listeningTreeTrackHeight`, and `newAudioTrackHeight()` uses it for every new audio track (all projects and windows, after restarts). With no saved height, new tracks fill the view as before. `setTrackHeight` (internal operations) doesn't touch it | `src/projectscene/internal/projectviewstate.cpp` |
| `0034-…notes-on-highlights` | `TrackHighlight.note`, saved after the colour as a percent-encoded fourth field (`start:end:color:note`); highlights without a note keep the 0.18.0 format, and both load. `TrackHighlightsModel.setHighlightNote`, and notes are kept when `applyColor` trims a highlight. In the tab's menu, a `TextInputField` under the colours edits the note (saved on Enter or when the field loses focus). A `HoverHandler` on the highlight shows the note in a small box under the tab, and the tab shows ✎ | `trackhighlightsattachment.cpp/.h`, `trackhighlightsmodel.cpp/.h`, `highlightcontroller.cpp`, `TrackItemsContainer.qml` |
| `0035-…hold-R-for-3-seconds-to-overdub` | `HoldRecordKeyFilter`, an application event filter installed by `RecordController::init`, accepts the ShortcutOverride for plain R (when a non-transient window has focus and no text field does, by `Qt::ImEnabled`), so the R shortcut doesn't fire, and handles the key itself. While recording, a press stops at once. Otherwise a release within 3 s toggles recording, and a 3 s hold calls `startOverdub()`: `IRecord::setNextStartTime(playhead)` (a default no-op in the interface; `Au3Record` uses it for the next `start()` only) and then `startWithNewTrack()`. Recording always plays the tracks it isn't recording into | `src/record/internal/holdrecordkeyfilter.cpp/.h`, `recordcontroller.cpp/.h`, `src/record/irecord.h`, `au3record.cpp/.h`, `src/record/CMakeLists.txt` |
| `0036-…merge-selected-tracks-right-click` | `TrackMergeController` (projectscene, per context; action `lt-merge-tracks`, "Merge selected tracks") is added at the end of the clip, multi-clip, selection and canvas right-click menus. It collects the selected tracks plus the tracks of selected clips, then `MixAndRender`s those wave tracks (highest rate, widest format). The mix replaces them at the first one's position, keeps its height, and gets all their highlights. One history state. It refuses while playing or recording, and explains how to select with fewer than two tracks | `src/projectscene/internal/trackmergecontroller.cpp/.h`, `projectscenemodule.cpp/.h`, `projectsceneuiactions.cpp`, the four `*contextmenumodel.cpp`, `src/projectscene/CMakeLists.txt` |
| `0037-…pin-highlights-as-previews-below-the-tracks` | A highlight's tab menu has "Pin below the tracks" (`TrackHighlight::pinned`, saved as a last `:p` field after the note). `PinnedHighlightsModel` lists the pinned highlights of all tracks in time order, each with 48 peak levels scaled to its own loudest point; TracksItemsView draws them as cards in a strip right under the last track (kept at the bottom of the view, over the last track, when there isn't room). Clicking a card selects that range on its track, moves the playhead to its start (`seekToTimeKeepingView`), scrolls there (`TimelineContext::showTimeRange`, centred when it fits) and to the track; ✕ on a card unpins it. One history state per pin or unpin | `src/projectscene/internal/au3/trackhighlightsattachment.cpp/.h`, `view/tracksitemsview/pinnedhighlightsmodel.cpp/.h`, `trackhighlightsmodel.cpp/.h`, `view/timeline/timelinecontext.cpp/.h`, `TracksItemsView.qml`, `TrackItemsContainer.qml`, `projectscenemodule.cpp`, `src/projectscene/CMakeLists.txt` |
| `0038-…a-new-project-shows-the-track-canvas` | With no tracks, the canvas Rectangle behind the tracks fills the whole track area (it used to be 0 px tall, leaving a new project plain). The bottom-edge `dragArea` reaches 3 px below the track (11 px tall, `anchors.bottomMargin: -3`), and its drag maths work from the track's edge (kept 10 px inside the view). The hover line gets a 1 px light edge so it shows over the dark canvas | `TracksItemsView.qml`, `TrackItemsContainer.qml` |
| `0039-…single-key-shortcuts-work-after-clicking-a-toolbar-control` | `UiContextResolver::currentUiContext` returns `UiCtxProjectFocused` on the project page unless the active navigation section is exclusive (a popup or dialog). The arrow keys are bound both to navigation (`nav-up` etc., context `CTX_NOT_PROJECT_FOCUSED`, higher priority) and to zoom/playhead (`CTX_ANY`), so before this a click on a toolbar button or dropdown — or no click yet — made them navigate instead of zoom | `src/context/internal/uicontextresolver.cpp` |
| `0040-…the-track's-bottom-edge-is-easier-to-grab` | The bottom-edge `dragArea` is 14 px (8 inside the track, 6 below), `preventStealing`, and shows a 2–3 px line with a 36×6 grip while hovered or dragged. The height follows the mouse from the press (`mapToGlobal`, target = press height + movement, capped so the edge stays 10 px inside the view) instead of adding step-by-step deltas. `newAudioTrackHeight()` leaves 28 px (was 14) when filling the view, so the edge sits clear of the horizontal scrollbar. The pinned strip, when it must cover the last track, stays 24 px above that track's edge | `TrackItemsContainer.qml`, `TracksItemsView.qml`, `projectviewstate.cpp` |
| `0041-…R-is-handled-by-the-focused-window` | Every window's `RecordController` installs an application-wide `HoldRecordKeyFilter`, and the newest one sees R first. The filter now takes R only when `ownsFocusedWindow()` holds (its context's `IMainWindow::qWindow()` is `QGuiApplication::focusWindow()` and a project is open); otherwise R falls through to the normal `record` shortcut, which records on the press. `RecordController::deinit` removes the filter | `src/record/internal/holdrecordkeyfilter.cpp/.h`, `recordcontroller.cpp/.h` |
| muse `0004-…dark-theme-by-default` | The default theme is Dark. On the first start of a version with this, `UiConfiguration::init` sets the current theme to Dark (follow-system off) once, recorded in `ui/application/listeningTreeDarkThemeApplied`, so a theme chosen later in Preferences › Appearance sticks | `muse/framework/ui/internal/uiconfiguration.cpp` |

To prefer another interface, add its name (lower case) to `LT_PREFERRED_RECORDING_DEVICES`
in `au3audiodrivercontroller.cpp`.

## The version number

`VERSION` holds Listening Tree's own version (`MAJOR.MINOR.PATCH`). It is what
the app, its About box and the updater show and compare. Audacity's version
(4.0.2) stays inside the build because Audacity's code uses it to decide which
project files it can open. `scripts/release.sh` updates `VERSION` for you.

## Working with Claude

The scripts that manage the source (`prepare-source.sh`, `save-patches.sh`,
`upgrade-audacity.sh`) and the tests (`tests/test-install-update.sh`) also run
on Linux, so a cloud session can prepare and check patches. Building the app
needs a Mac, either yours or GitHub's (the Build workflow).
