# Time and Focus Announcer

An all-in-one accessible audio timepiece and productivity suite for [NVDA](https://www.nvaccess.org/).

- **Author:** Kailas Eknath Bhoye
- **Version:** 1.2.2
- **License:** MIT
- **Requires:** NVDA 2026.1 or later (last tested with NVDA 2026.3.3)

## Overview

Time and Focus Announcer brings together an accessible spoken clock, a precision countdown timer, a full Pomodoro focus engine, and a library of premium audio earcons, all designed from the ground up for NVDA users. Every setting is reachable with a clear, direct accessible label, and every feature works the same way whether you are checking the time, running a focus session, or staying on top of your posture and hydration through the day.

## Features

- **Spoken Clock:** Announces the time on demand, with seconds-level precision and the full date on repeated presses.
- **Precision Countdown Timer:** Set a timer in hours, minutes, and seconds. Supports durations of up to 24 hours (23:59:59).
- **Pomodoro Focus Engine:** A complete focus and break session cycle with configurable durations in hours, minutes and seconds (up to 999 hours each for focus and break) and spoken transitions.
- **Ambient Clock Pulse:** An optional, unobtrusive tick for a steady sense of time passing. Choose how often it ticks: every 1 second (continuous), every 3 seconds, every 5 seconds, every 10 seconds, every 30 seconds, or every 60 seconds (a minute pulse), or a custom time from 1 to 60 seconds. When Custom is chosen, a box for the seconds appears, and it disappears again when another choice is made. Two tick sounds are available, a standard tick and a louder tick, and a shortcut switches between them.
- **Scheduled Announcements:** Automatic periodic time announcements, limited to the hours you actually want them.
- **12 Premium Audio Earcons:** A curated set of chime soundpacks, cycled with a single shortcut.
- **Session & Uptime Tracking:** Reports both the current NVDA session runtime and overall Windows uptime.
- **Health Reminders:** Gentle, optional hourly nudges to stay hydrated and mind your posture.
- **Quiet Lock Screen:** By default the add-on does not play sounds or announcements while Windows is locked. It checks Windows' own lock state, the lock screen picture and the sign-in screen, so it stays quiet on laptops with the lid open and on desktop PCs, including PCs without a password. To hear them on the lock screen, tick Announce and play sounds while Windows is locked in the Advanced tab.
- **Battery Warnings:** With the battery option ticked, periodic announcements mention the battery only when it is critical (20 percent or lower and not charging). A separate checkbox, Also announce the battery status when the time shortcut is pressed manually, adds the current battery status when you press the time shortcut yourself. It is off by default. In the settings, the Test button speaks the battery state straight away.
- **Quiet Bell While Ticking:** While the ambient clock or a continuously ticking countdown timer is running, the bell stays quiet and only the time is spoken. While the ambient clock is on, Pomodoro focus and break alerts are also spoken only. The optional Bell together with ticks setting changes this.
- **Reverse Arrow Keys Option:** Number boxes use the standard arrow keys by default: Up increases and Down decreases. In the Advanced tab, the Reverse arrow keys in all number boxes checkbox switches this around for every number box in the add-on.

## Installation

1. Download the add-on file.
2. Open the downloaded file. NVDA will ask if you want to install it. Choose **Yes**.
3. Restart NVDA when it asks you to.

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `NVDA+Shift+T` | Announce the current time. Using NVDA's standard multi-press timing, press twice quickly for exact seconds, or three times quickly for the full date (presses beyond three are ignored). **By default (Separate Mode)**, each press speaks only its own item across all modes—whether the bell is on or off, whether the ambient clock is running or off, and whether a countdown timer is active (1x: current time only; 2x: exact seconds only, cancelling any unfinished speech from the first press; 3x: full day and date only). When **Combine time, exact seconds, and date into one fluent announcement when pressing NVDA+Shift+T multiple times** is checked in the Advanced tab, repeated presses merge into one continuous announcement across all modes (2x speaks the current time followed by exact seconds; 3x speaks the current time, exact seconds, and full date together). |
| `NVDA+Control+Shift+T` | Set up a precision countdown timer, or check the time remaining on an active one. |
| `NVDA+Control+Shift+P` | Start or stop a focus session with your saved focus and break time. While a session is running, press once to hear the time left, and press twice quickly to stop it. |
| `NVDA+Control+Shift+F` | Open the Focus Session dialog to set the focus and break time and start a session. |
| `NVDA+Control+Shift+U` | Report the current NVDA session runtime and Windows uptime. |
| `NVDA+Control+Shift+M` | Mute or unmute automated periodic announcements. |
| `NVDA+Control+Shift+K` | Turn the ambient mechanical clock pulse on or off. |
| `NVDA+Control+Shift+J` | Switch between the standard tick and the loud tick. |
| `NVDA+Control+Shift+B` | Quick-cycle through the available audio earcon soundpacks. |
| `NVDA+Control+Shift+H` | Turn hourly health companion reminders on or off. |
| `NVDA+Control+Shift+A` | Open the Time and Focus Announcer settings dialog. |

## Settings

The settings dialog (`NVDA+Control+Shift+A`) is organised into three tabs: **General**, **Schedule**, and **Advanced**. Each tab is preceded by a clear description of what that section controls, so every option is easy to find and understand with a screen reader.

## What's New in v1.2 to v1.2.2

### What's New in Version 1.2.2

- The add-on name now uses the word "and", so it is spoken correctly at every symbol level.
- Countdown and focus timers now stay accurate after sleep or when the computer is busy, and stop when plugins are reloaded.
- A running timer or focus session is no longer replaced by a new one.
- Health reminders are added only to announcements made on the hour.
- Fixed Windows uptime after long periods without a restart, and wording such as "1 minute".
- Repeated presses of the Test and Play Chime buttons are limited.
- Settings are not opened on secure screens, and automatic announcement errors are logged.
- Tested version updated to NVDA 2026.3.3.

### What's New in Version 1.2.1

- **Separate by Default & Optional Combined Multi-Press Mode (`NVDA+Shift+T`):** Repeated presses of `NVDA+Shift+T` now work in **Separate Mode** by default across all conditions—whether the bell is on or off, whether the ambient clock is running or off, and whether a countdown timer is active. On a 1x press, NVDA speaks only the current time; on a 2x quick press, it cancels any pending speech from the first press and speaks only the exact time with seconds; and on a 3x quick press, it speaks only the full day and date. Added a new checkbox in the Advanced tab—*Combine time, exact seconds, and date into one fluent announcement when pressing NVDA+Shift+T multiple times (2x speaks time + exact seconds; 3x speaks time + exact seconds + full date; leave unchecked to speak each press separately)*—so when checked, repeated presses merge previous items into one fluent announcement across all modes (2x speaks time + exact seconds together; 3x speaks time + exact seconds + full date together).

### What's New in Version 1.2

- **Focus Session dialog:** a new shortcut, `NVDA+Control+Shift+F`, opens a dialog for setting up a focus session, like the countdown timer dialog. Set the focus time and the break time in hours, minutes and seconds and start the session; the boxes begin with your last values. A focus or break time of zero is not accepted. The focus session shortcut `NVDA+Control+Shift+P` works as before: it starts or stops a session with your saved times, and while a session is running one press tells you the time left and two quick presses stop it.
- **Bell together with ticks (optional):** a new checkbox in the Advanced tab, Play the bell even while the ambient clock or a timer is ticking, lets the bell play with periodic announcements, the time, date and seconds shortcuts, Pomodoro alerts, and the countdown timer finish bell while ticks are running. The ticks pause briefly while any of these bells plays, including the bell that finishes a countdown timer, so the sounds never overlap. It is off by default. The bell previews in the settings, the chime test and the earcon shortcut also play while ticks are running when this option is on.
- **Bells one after another:** if two automatic bells would play at the same moment, for example a periodic announcement and the countdown timer finish bell, they now play one after the other instead of on top of each other.
- **Do not disturb with full screen apps:** the option Do not disturb when fullscreen apps or games are active, now found in the Advanced tab, uses Windows' own detection of full screen apps, games and presentations, and it works on every monitor. Normal maximized windows are no longer treated as full screen. It keeps periodic announcements quiet during full screen. A second checkbox, Pause the ambient clock when a fullscreen app or game is active, decides separately whether the ambient clock ticks during full screen. It is ticked by default; untick it to keep the ambient clock ticking.
- **New ambient clock frequency and custom interval:** the ambient clock can now also tick every 30 seconds, in addition to every 1, 3, 5, 10 and 60 seconds. The Clock Pulse Frequency list also ends with a Custom choice; when selected, a number box for 1 to 60 seconds appears so you can set your own tick interval (and is hidden whenever another choice is selected), following the Reverse arrow keys setting like the other number boxes.
- **Time shortcut press limit and multi-press timing:** `NVDA+Shift+T` uses NVDA's standard multi-press detection timing (presses must be made quickly in succession to count as 2x or 3x; slower presses announce the current time again) and responds strictly up to three quick presses (1x for time, 2x for exact seconds, and 3x for the full date), ignoring any extra presses beyond three.
- **Focus returns where you were:** when you close the Countdown Timer, Focus Session or Settings window, the focus goes back to the window you were using before.

## License

Released under the MIT License. See [LICENSE.txt](LICENSE.txt) for the full text.
