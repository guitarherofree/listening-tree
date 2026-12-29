# Patches from 0.19.0–0.21.0 (not applied)

0.22.0 went back to 0.18.0 and kept only the resizing work. These patches were
taken out and are kept here for reference. `scripts/prepare-source.sh` does not
apply anything in this folder.

They were written on top of each other, in this order, after
`0033-…a-dragged-track-height-stays`. Bringing one back means applying it in a
work tree and fixing conflicts with whatever has changed since.

| Patch | What it did (released in) |
| --- | --- |
| audacity `0034` | Notes on highlights, shown on hover (0.19.0) |
| audacity `0035` | Hold R for 3 seconds to overdub from the playhead; R records on release (0.19.0) |
| audacity `0036` | Merge selected tracks from the right-click menu (0.19.0) |
| audacity `0037` | Pin highlights as previews below the tracks (0.20.0) |
| audacity `0038` | Dark canvas in an empty project; first grab-zone change; hover-line edge (0.20.0) |
| audacity `0039` | Arrow keys and other single-key shortcuts work after clicking a toolbar control (0.21.0) |
| audacity `0040` | Easier grab zone (never released; its handle is part of 0.22.0's `0034`) |
| audacity `0041` | R taken only by the focused window's filter (never released) |
| muse `0004` | Dark theme by default, set once (0.21.0) |
