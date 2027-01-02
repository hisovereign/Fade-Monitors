# Fade-Monitors — Technical Design Disclosure

**Author:** hisovereign
**Date:** 2027-01-01
**Project:** Fade-Monitors (multi-monitor brightness dimming)
**Status:** Public disclosure. All mechanisms below were implemented and
released in prior tagged versions of this repository (see git history
and release notes for dates, starting 2026-04).

This document describes the mechanisms Fade-Monitors implements and
the specific problems they solve, so the behaviour is documented
independently of the source tree. It is written for a technically
competent reader who has not read the code.

Companion project: **Ultraspan** (multi-monitor wallpaper manager) —
https://github.com/hisovereign/Ultraspan. Shared coordination
patterns are described in §9.

---

## 1. The problem

On a multi-monitor X11 desktop, it is useful to dim non-active
monitors while keeping the monitor under the mouse at full brightness,
and to vary brightness by time-of-day and by user idleness. XRandR
exposes a per-output brightness control (`xrandr --output OUT
--brightness b`, 0.0–1.0) and a per-output gamma control
(`--gamma r:g:b`, per-channel floats). Neither is tied to pointer
position or to idle time by the desktop — a userspace daemon is
needed.

---

## 2. Mouse-region brightness

The daemon polls pointer position every `MOUSE_INTERVAL` seconds via
`xdotool getmouselocation --shell`, which reports `X` and `Y` in
root-window coordinates. It resolves which monitor contains the
pointer using the per-monitor bounding boxes computed from
`xrandr --listmonitors`:

    if X >= x1 and X < x2 and Y >= y1 and Y < y2:
        active_monitor = monitor_i

The pointer is considered to be on the first monitor whose rectangle
contains it. If the pointer is not on any monitor (e.g. moved to a
screen edge), the first monitor is chosen as a fallback.

For each monitor the target brightness is:

- `DAY_ACTIVE_BRIGHTNESS` if the monitor is `active_monitor`,
- `DAY_DIM_BRIGHTNESS` otherwise,

when the day/night state is `day`; the `NIGHT_*` values are used in
`night` state (§3). A hard floor `MIN_BRIGHTNESS = 0.1` is applied to
the active monitor: a brightness below this is clamped to 0.1,
because very low xrandr brightness values produce visibly banded
output on most panels. The dim monitor is not floored (it can reach
0.0).

**Per-instance xrandr.** The daemon tracks the current brightness per
monitor (`MON_CURRENT_BRIGHT[mon]`). Whenever the target for any
monitor differs from the current value, it runs a smooth transition
(§5) to the new targets rather than issuing a single xrandr call.

---

## 3. Day/night schedule

`DAY_START` and `NIGHT_START` are 4-digit 24-hour times (`HHMM`). The
day state is derived by:

    now = HHMM
    if NIGHT_START > DAY_START:
        night = (now >= NIGHT_START) or (now < DAY_START)
    else:
        night = (now >= NIGHT_START) and (now < DAY_START)

i.e. a night window that wraps midnight (e.g. `1700`–`0730`) is
handled by the first branch; a night window contained within a day
(e.g. `2000`–`2300`) by the second. When the state changes, the
day/night active and dim brightness values are swapped and the
transition runs.

Gamma control is a separate, optional layer (§4).

---

## 4. Per-monitor gamma

When `ENABLE_GAMMA=true`, xrandr's `--gamma r:g:b` is used per output.
`DAY_GAMMA` and `NIGHT_GAMMA` are `r:g:b` triplets. The day/night
transition interpolates gamma **channel by channel** over the same
number of steps as the brightness transition, so the RGB tint changes
smoothly alongside the brightness. If `ENABLE_GAMMA=false`, the daemon
writes `1.0:1.0:1.0` on a state change and remembers it, so that if
the user later enables gamma there is no stale tint on the panel.

---

## 5. Transitions: interpolation + transition lock

Three transition "modes" are supported: `mouse` (pointer crossing
monitor boundary), `idle` (idle → active or active → idle), `time`
(day ↔ night). Each has independent `SMOOTH_DIM_*_STEPS` and
`SMOOTH_DIM_*_INTERVAL` parameters and an `INSTANT_*_DIM` boolean.

For a non-instant transition, the daemon computes, per monitor, the
per-step delta:

    step_delta = (target - start) / steps

and loops `for step in 1..steps`: computes the interpolated
brightness, calls `xrandr --output mon --brightness value` (and
`--gamma` during a gamma transition), then `sleep interval`. At the
final step it writes the exact target values and records them in
`MON_CURRENT_BRIGHT[mon]`.

**Transition lock.** A `flock`-held file
(`~/.fade_mouse.transition.lock`) serializes transitions: if the
mouse-idle transition attempts to run while a time transition is in
progress, it exits without interrupting it. This prevents two
overlapping transitions from each setting the per-output brightness,
which would otherwise interleave and produce flicker.

---

## 6. Idle detection with sleep guard

`xprintidle` returns the user's idle time in milliseconds. The daemon
divides by 1000 for idle seconds and compares against `IDLE_TIMEOUT`.
To avoid treating a post-sleep system as "idle for hours" (the timer
often reports a large elapsed value immediately after resume because
the wall clock advanced during sleep), the idle check also reads
`/sys/power/resume_time` and if the elapsed since that timestamp is
less than 30 s, reports idle as 0. This causes the daemon to resume
`active` state after waking rather than staying in `idle`.

Idle dimming is toggled by an inverse-flag file:
`~/.idle_dim_enabled` present means idle dimming is **disabled**.
This inversion is historical — the file was added later than the
mouse-dimming file, and the script kept the inversion for backward
compatibility.

---

## 7. `reload` mode for GUI-triggered changes

GUI edits to any config value write the key to
`~/.config/fade-monitors/config` via `fade-monitors set KEY VALUE`
and touch the reload flag. The daemon sees the flag and re-reads the
config. The straightforward implementation would then call
`apply_time_transition`, which runs the configured smooth transition
— 20 xrandr calls per monitor at `SMOOTH_DIM_TIME_INTERVAL` seconds
apart. On some panels each xrandr call causes a visible flicker; a
20-step transition on every slider tick looks like a strobe.

The daemon therefore has a fourth transition mode, `reload`, which is
equivalent to `time` but with `steps=1`, `interval=0`,
`instant=true`. Reload-triggered transitions use `reload` mode and
apply instantly (one xrandr call per monitor via
`parallel_xrandr_brightness`). Real day ↔ night transitions continue
to use `time` mode. GUI-driven edits thus change the display in a
single xrandr round-trip rather than a 20-step animation.

---

## 8. Safety refresh

`SAFETY_REFRESH_INTERVAL` seconds after the last safety refresh, the
daemon re-applies each monitor's current target brightness. Some
monitor/driver combinations occasionally reset their brightness after
DPMS events or output hotplug; the safety refresh re-asserts the
daemon's intended state. A value of 0 disables it. The safety refresh
does not invoke transitions — it writes the target values directly.

---

## 9. Shared coordination patterns

The following patterns are common to Fade-Monitors and its companion
project Ultraspan. They are described in this project's context; the
companion project documents the same patterns for its own
mechanisms.

**Config as a flat KEY=VALUE file.** `~/.config/fade-monitors/config`
is the source of truth. The GUI writes it; the daemon reads it. No
IPC except a single "reload" flag file whose mtime triggers a re-read.

**Reload via flag file.** GUI edits touch a flag file
(`~/.fade_mouse.reload`). The daemon polls the flag; when present, it
reads the config fresh.

**Status via JSON snapshot + periodic poll.** The daemon writes a
JSON status file (`~/.fade_mouse.status.json`). The GUI reads it on a
`GLib.timeout_add(2000, ...)` tick.

**Toggle files.** Boolean state files (`~/.fade_mouse_enabled`,
`~/.idle_dim_enabled`). Presence means on or off; exact polarity
differs per file (historical). The GUI can create or delete the file
without involving the daemon; the daemon polls existence.

**Custom shortcuts via Cinnamon's keybinding schema.**
`org.cinnamon.desktop.keybindings.custom-keybinding` schema entries
under `/org/cinnamon/desktop/keybindings/custom-keybindings/customN/`.
The GUI writes `binding` (a strv; a single accelerator is
`['<Super><Alt>m']`), `command`, and `name`. Cinnamon only re-reads
custom shortcuts when `custom-list` changes; the GUI's write path
calls `Gio.Settings.sync()` after `set_strv` on the slot (so the
binding is committed before Cinnamon reads) and then reverses the
order of `custom-list` (so the new content is different — the
"reverse the list" trick is what Cinnamon's own settings dialog does,
per Cinnamon's `CustomKeyBinding` code).

**Transient popup via systemd-run.** Any transient window (e.g.
the settings GUI spawned from a menu) runs inside
`systemd-run --user --no-block`. Because the default
`KillMode=control-group` kills subprocess children when the parent
exits, long-lived actions use signals (`os.kill`) or are spawned into
their own systemd unit (`systemd-run --user --no-block`), not
`subprocess.Popen`.

---

## 10. What is claimed

Prose summary of the mechanisms the author considers the specific
contributions of this project (not claim language):

1. **Mouse-region brightness**: per-output XRandR brightness driven by
   root-coordinate pointer resolution against monitor rectangles,
   with a per-monitor active/dim target and a hard floor on the active
   monitor. (§2)
2. **Per-channel gamma interpolation on day/night transitions**,
   applied alongside the brightness interpolation with the same step
   count and interval. (§4)
3. **A `reload` transition mode** with `steps=1, interval=0,
   instant=true` to distinguish GUI-triggered reloads (instant) from
   real day/night transitions (smooth). (§7)
4. **Post-sleep idle reset**: reading `/sys/power/resume_time` to zero
   the idle counter immediately after wake. (§6)
5. **Transition lock via `flock`** to serialize overlapping brightness
   transitions. (§5)
6. **Custom shortcut management from the GUI**: writing Cinnamon
   custom-keybinding schema entries directly (with `Gio.Settings.sync`
   and `custom-list` reversal to make the change take effect without a
   Cinnamon restart). (§9)

---

*This document is maintained alongside the source code. The git log
for this file, the tagged release notes, and the public repository
provide the dated record of disclosure.*