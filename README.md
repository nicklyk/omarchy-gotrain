# GoTrain for Omarchy

Brings workout data from [GoTrain](https://niclick.org/GoTrain) — a
backend-less PWA that keeps everything in one browser `localStorage` key — onto
an Omarchy desktop, and keeps it there.

A bar pill shows the weight-lifting icon, turning urgent once you are overdue.
Clicking it opens recent sessions, this week's count and an eight-week muscle
balance, a Progress tab showing how the load on each exercise has moved, and a
Settings tab. Right-click the pill to import the newest export from your
drop folder, middle-click to refresh it. A `gotrain` CLI does the same from a
terminal.

Nothing syncs on its own: there is no daemon, no timer, and no background
network traffic. You move the data when you want to.

| Overview | Progress | Settings |
|---|---|---|
| ![Overview tab](docs/preview-overview.png) | ![Progress tab](docs/preview-progress.png) | ![Settings tab](docs/preview-settings.png) |

## Getting data across

GoTrain has no server, so "sync" means getting `tp4_state` off the phone.
Three routes, in the order you will probably want them:

**Export, then share.** In GoTrain: Settings → Data → *Export*, which writes a
`.json` onto the phone. Share that file with LocalSend (or AirDrop) and send it
here; `gotrain sync`, or the ⤓ button in the panel, then picks up the newest
export from `~/Downloads`. Encrypted, no size limit, and nothing to set up
beyond LocalSend on both ends.

A plain sync imports one file: the newest that is a GoTrain export at all.
Files it cannot read are skipped and named, so a half-downloaded file does not
block a good one behind it. The panel's *waiting* count asks the same question,
so it is 0 or 1 and clears once you sync. `gotrain sync --all` imports every
match, oldest first. Workouts from all of them are merged, but the plan library
only ever comes from the newest: an older file never replaces the library of
a newer one, even when the newer one was imported on an earlier run.

Two steps rather than one because iOS will not offer LocalSend for a `.json`
handed to it by a web share sheet. The app used to have a *Send to PC* button
that tried; the file had to be saved to the phone first regardless, so the
button was removed rather than left as a dead end.

**Pairing code.** Run `gotrain pair` (or the QR button in the panel). It
prints a QR code and listens on your LAN for one transfer, then exits. In
GoTrain: Settings → Data → *Scan PC code*. The code carries the newest
workout this machine already holds, so a routine sync sends only what
changed — a single workout is well under a kilobyte.

Worth knowing: that transfer is plain HTTP across your local network. Anyone
on the same Wi-Fi could read it. Sharing the export with LocalSend is
encrypted; prefer that when you have the choice.

**A file.** `gotrain import path/to/export.json` takes whatever arrives by any
other means — a cable, an email to yourself, a browser download.

## Firewall

Omarchy denies incoming connections by default — its installer opens exactly
one port for device-to-device transfer, `53317` for LocalSend. The pairing
receiver uses `8765`, so it needs one rule before a phone can reach it:

```bash
sudo ufw allow 8765/tcp comment 'gotrain pair'
```

Without it the phone just reports "cannot connect": ufw drops the SYN and
nothing on this side ever sees a request. `gotrain pair` checks for the rule
and refuses to print a QR code that cannot work; `gotrain doctor` explains
why, and will name the address that was blocked and when.

Nothing listens on the port except during the few minutes `gotrain pair` is
running, and the receiver wants a 128-bit token and serves exactly one
transfer, so an idle open port simply refuses connections.

Sharing an export needs no rule of its own — LocalSend's port is already
open.

## Commands

| Command | What it does |
|---|---|
| `gotrain sync [--all]` | Import the newest export from the watch folders, or every match |
| `gotrain import FILE…` | Import specific files |
| `gotrain pair [--port N] [--force]` | Show a QR code and receive one transfer; `--force` skips the firewall check |
| `gotrain progress [name]` | How the load on each exercise has moved |
| `gotrain records` | Best ever load per exercise |
| `gotrain doctor` | Why the phone cannot reach this machine |
| `gotrain config list\|get\|set` | Show or change settings |
| `gotrain today [--json]` | What was done today; exits 1 if nothing, so `&&` works |
| `gotrain status [--json]` | Days since last workout, this week, total |
| `gotrain list [-n N]` | Recent workouts, with how long each took |
| `gotrain show ID` | One workout, exercise by exercise, and how long it took |
| `gotrain stats` | Totals, date span, muscle groups, frequent exercises |
| `gotrain export [-o FILE]` | Write a merged `tp4_state` to load back into GoTrain |
| `gotrain export --csv [-o FILE]` | One row per exercise per session, for a spreadsheet; the last column, `workout_min`, is the session's length |

A workout's length is the time from its first ticked set to Finish, which the
phone records since GoTrain v42. Workouts from before then, or whose span is
negative or a day or more (a wrong clock, or one resumed the next day), show
no length rather than a wrong one -- the same rule as the app's History.

Every command can be piped into `head` or similar. If the reader stops early,
`gotrain` exits quietly with status 141, as `cat` would, rather than printing a
traceback.

## Progress

GoTrain stores the load you set for each exercise alongside every session, so
the archive already holds a dated series per movement. The **Progress** tab and
`gotrain progress` read it back:

```
  exercise                 now    best   change   trend
  Leg Press               60kg    60kg    +20kg   ▁▁▁▁▄▄▄████████████ *
  Chest Press             30kg    30kg    +10kg   ▁▁▁▄▄▄████████████ *
  Shoulder Press          10kg    15kg     -5kg   ███▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁
```

Name one exercise (`gotrain progress "Leg Press"`) for its full dated series
with the step changes marked, or `gotrain records` for the best ever lift per
exercise and the date you first hit it. The name is matched without regard to
case, umlauts included (`progress überkopfdrücken` finds "Überkopfdrücken"), and
a name that is not in the archive gets the closest ones suggested back.
The same rule groups exercises everywhere: if you renamed "Bench Press" to
"Bench press" on the phone, or a second plan has it with a trailing space,
`progress`, `records`, `stats` and the Progress tab still show one exercise
with one record, under the spelling you used most recently.

Importing a workout that beats a previous best says so in the notification —
*"Imported 1 workout · PR: Leg Press 60 kg"*. A first import stays quiet rather
than declaring every exercise a record.

Direction is shown by an arrow and a signed number, not by colour alone: on
themes like `white` the accent and urgent colours are both greys, so a
colour-only cue would say nothing at all there.

Exercises measured in time rather than weight (a treadmill, say) are tracked
the same way in minutes.

An exercise you skipped is not a session. GoTrain still writes it into the
workout, with the plan's load, so it is left out of the progress series,
`gotrain records` and the import notification's PRs. A workout from an older
GoTrain that did not record what was done still counts.

An exercise you cut short is. The sets you ticked count towards the muscle
groups in `gotrain stats` and the popup, and the exercise counts among the
most frequent, even though it was never marked done.

## Settings

The popup has three tabs. **Settings** covers everything worth tuning:

| Setting | Effect | Stored in |
|---|---|---|
| Show day count | Adds `4d` beside the icon in the bar | `shell.json` bar entry |
| Overdue after | Days before the icon turns urgent | `config.json` |
| Pairing port | Port `gotrain pair` listens on | `config.json` |
| Pairing window | How long `pair` waits before giving up | `config.json` |
| Drop folder | Where `gotrain sync` looks for exports | `config.json` |
| GoTrain address | Where your copy of the PWA is served from | `config.json` |

**GoTrain address** only matters if you host the app yourself. It is what the
↗ button in the Overview tab opens, and the pairing receiver derives its
allowed origin from the same value — so a self-hosted copy can reach the
endpoint instead of being turned away for coming from the wrong site. A bare
host is fine (`gym.example.com/gotrain` becomes `https://gym.example.com/gotrain`),
and leaving the field empty puts it back to `https://niclick.org/GoTrain`.

Appearance lives on the bar entry, because it is presentation and applies the
moment you click. Everything else lives in the CLI config so a terminal
`gotrain status` can never disagree with the pill about whether you are
overdue.

A workout finished with nothing done -- no set ticked, no exercise marked --
is still archived and listed, but it does not count as training: it does not
reset the overdue count, the week count or `gotrain today`.

The same settings from a terminal:

```bash
gotrain config list
gotrain config set staleDays 5
gotrain config get port
gotrain config set appUrl https://gym.example.com/gotrain
gotrain config set appUrl ''          # back to the default
```

`config set` validates ranges and rejects unknown keys, and only writes what
differs from the defaults — so an untouched install has an empty (or absent)
config file. If `config.json` exists but cannot be read, `config set` refuses
to write rather than replace it with defaults. Change the pairing port and you will need a matching firewall
rule; the tab says so, and `gotrain doctor` will confirm it.

The day count is only hidden, not lost: it stays in the pill's tooltip
alongside the last plan name and this week's total.

IPC entry points, for keybindings:

```bash
omarchy-shell nicklyk.gotrain toggle       # open or close the popup
omarchy-shell nicklyk.gotrain sync         # same as the ⤓ button
omarchy-shell nicklyk.gotrain settings     # open straight to the Settings tab
omarchy-shell nicklyk.gotrain toggleDays   # show/hide the day count
```

## Tests

```bash
tests/run
```

Covers import and merge, refusal of malformed exports and unreadable config,
which file `sync` picks and that the panel's waiting count agrees with it, the
plan library surviving `sync --all`, progression figures against a fixture with
known numbers, skipped exercises staying out of progress and records,
personal-record detection including the first-import guard, the panel
payload (with an empty archive as well as a full one), config validation, and
that the receiver's allowed origin follows the configured address. It also
checks the manifest, that the CLI survives a clone executable, and that the QML
parses.

Every test runs against a throwaway `XDG_DATA_HOME`, so it never reads or
writes the real archive. It starts no servers, touches no firewall rules and
does not talk to the running shell -- safe to run on the machine you use.

Checks are written to fail when the behaviour breaks, not merely to pass today:
each one was confirmed by breaking the code under it and watching it go red.

## Where things live

```
~/.local/share/gotrain/gotrain.db      SQLite archive
~/.local/share/gotrain/snapshots/      every accepted import, kept verbatim
~/.config/gotrain/config.json          watch folders, port, thresholds
```

Workouts are keyed by GoTrain's own history id and merged, never replaced. An
export that is malformed is refused as a whole: nothing is imported and no
snapshot is kept. Given several files, `gotrain import` refuses only the bad
ones: the rest are imported and their records reported, and it still exits 1
so a script notices. A phone-side reset, a pruned history, a workout deleted in the app, or switching
between the home screen app and Safari cannot remove what this machine already
recorded — which is also
why `gotrain export` is useful: it writes a merged state you can load back
into either.

Config keys that `gotrain config set` accepts (and the panel's Settings tab
edits): `staleDays`, `port`, `pairTimeout`, `watchDir`, `appUrl`.
Editable only by hand in `config.json`: `watchDirs` (the list form of
`watchDir`, for more than one drop folder), `watchGlobs` and `maxUrlPayload`.
The pairing receiver's allowed origin is not a setting: it is always derived
from `appUrl`, and an `origin` written into `config.json` is ignored with a
warning.

## Requirements

| | |
|---|---|
| Omarchy | 4.x (Quickshell shell with plugin support) |
| Python | 3.9+, **standard library only** — no pip packages |
| `qrencode` | only for `gotrain pair`; everything else works without it |
| LocalSend | optional, on both devices, for the share-sheet route |

No build step, no runtime dependencies to install, no network access except
the pairing receiver you start yourself.

## Install

```bash
omarchy plugin add https://github.com/nicklyk/omarchy-gotrain.git --enable
ln -s ~/.config/omarchy/plugins/nicklyk.gotrain/bin/gotrain ~/.local/bin/gotrain
```

The symlink has to live outside the plugin directory — `omarchy plugin
validate` rejects symlinks inside one. It is optional; it only puts `gotrain`
on your `PATH`, and the widget always calls its own bundled copy.

If you want the pairing code to work, open the port once:

```bash
sudo ufw allow 8765/tcp comment 'gotrain pair'
```

## Removal

```bash
omarchy plugin remove nicklyk.gotrain
rm -f ~/.local/bin/gotrain
sudo ufw delete allow 8765/tcp          # only if you added the rule
```

That leaves your workout archive alone. To delete that too:

```bash
rm -rf ~/.local/share/gotrain ~/.config/gotrain
```

## What it writes

Nothing is changed without you asking for it:

- `~/.local/share/gotrain/` — the workout archive and raw snapshots, written
  when you import.
- `~/.config/gotrain/config.json` — created the first time you change a
  setting, and only holds keys that differ from the defaults.
- `~/.config/omarchy/shell.json` — only the plugin's own bar entry, and only
  when you toggle *Show day count*. No other part of the file is touched.

It never edits your firewall, never installs packages, and never runs anything
at boot or on a timer.

## iOS notes

The home screen web app and Safari keep **separate** `localStorage`
containers, so each holds its own independent history. GoTrain warns before
sending a state that still looks like a fresh install, which is what you would
see if you opened the wrong one. The desktop archive merges both.

Safari has no `BarcodeDetector`, so GoTrain inlines
[jsQR](https://github.com/cozmo/jsQR) (Apache-2.0) to scan the pairing code,
and no Local Network Access, so the transfer is a top-level navigation rather
than a `fetch` — a plain `fetch` to a LAN address is blocked as mixed content
from an HTTPS page.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).

The desktop plugin and the [GoTrain app](https://github.com/nicklyk/GoTrain)
it syncs from are both free software: you may use, study, change and share
them, and anyone you pass a modified version to gets those same freedoms.
