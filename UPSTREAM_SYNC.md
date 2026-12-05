# dwmc upstream sync ledger

Maintained by the `dwmc-upstream-sync` skill. A hint, not the source of truth - the code is.

Source: the user's dwm fork, `~/.config/dwm` `master` (<https://github.com/ornfelt/dwm>).
Specification: dwmr, `~/Code2/Rust/dwmr` - its `UPSTREAM_SYNC.md` decides each row first.
Baseline: `723a850` - Status bar font Propo, start dwmblocks with sb-start (2026-10-31), dwmr `ffeda55`, dwmc `6a21ee1`.
Everything up to and including the baseline was ported before this ledger existed.
High-water mark: `1f871ba` `update upstream sync ledger` (every row up to and including this one is decided)
dwm HEAD when last checked: `1f871ba` `update upstream sync ledger` (2026-12-05)
Remaining: `0` (`pending` and `asked` rows; `0` of them wait on dwmr)

Statuses: `pending` (not looked at yet, or waiting on dwmr), `ported` (the change carried over
1:1), `adapted` (ported, but reshaped - by dwmr, or for dwmc), `partial` (part ported, part
skipped - the notes say which), `skipped` (not ported - the notes start with the reason),
`asked` (waiting on an answer from the user, nothing written).

Origin: `own` (the user's own dwm commit), `suckless` (a suckless dwm commit landed in the fork by
`dwm-upstream-sync`), `merge` (a merge commit). Kind: `code`, `config`, `docs`, `build`,
`housekeeping`. Both are copied from dwmr's row.

Handling, measured against dwmr's row: `as-is` (dwmc does what dwmr did - ported the same change,
or skipped for the same reason), `needed` (dwmc differs from dwmr because C needs it: a fix dwmr
skipped as not applicable to Rust, a build change, a C-only safety detail), `requested` (the user
asked). Anything but `as-is` has an entry under Special handling.

Skip reasons: dwmr's (`housekeeping`, `already in dwmr`, `not applicable (rust)`,
`not applicable (build)`, `no counterpart`, `deviation`, `declined`, `merge, changes nothing`),
marked `(follows dwmr)` when taken over, plus `already in dwmc` for the
commits dwmc decided itself.

| # | Date | dwm commit | Origin | Kind | Subject | dwmr | Status | Handling | dwmc commit | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 2026-11-06 | `cd7786d` | own | code | Window title in the bar after the layout symbol, mod-ctrl-w toggles it | ported d29cfe8 | ported | as-is | `790b2f1` | Ported by hand before this ledger had rows (found by subject, no trailer): drawbar draws the selected window's name while `showtitle` is set, `toggletitle` flips it on all monitors, propertynotify redraws; `showtitle` in config.def.h and config/config.h, dwmc.1/README. |
| 2 | 2026-11-08 | `b02c775` | own | code | Shorten long window titles in the bar, mod-ctrl-shift-w toggles it | ported b7ef526 | ported | as-is | `54db489` | Ported by hand before this ledger had rows (found by subject, no trailer): `shortentitle()` in util.c, config.h variables `shorttitle`/`titlehead`/`titletail`, func `toggleshorttitle`; dwmr's 1..=255 load-time check is a runtime one (the variables are not constant expressions), unit test in test.c. |
| 3 | 2026-11-15 | `746b6a7` | own | code | focusonnetactive: a _NET_ACTIVE_WINDOW request from a pager or tool shows the window's tag and focuses it | ported 5a0382e | ported | as-is | `ad61969` | Ported by hand before this ledger had rows (found by subject, no trailer): clientmessage `_NET_ACTIVE_WINDOW` with source 2 views and focuses, else urgency hint; dwmc.1/README. |
| 4 | 2026-12-02 | `03770bc` | own | housekeeping | update skill file for syncing upstream: one commit line per tip of the high-water mark | skipped - | skipped | as-is | - | housekeeping (follows dwmr): dwm's own `dwm-upstream-sync` skill file (dwmc's skill got the same rule in 95a089e). |
| 5 | 2026-12-05 | `2d84224` | own | housekeeping | update upstream sync ledger | skipped - | skipped | as-is | - | housekeeping (follows dwmr): dwm's sync ledger. |
| 6 | 2026-12-05 | `96c200b` | suckless | code | check and restrict size hint values | ported 6f70878 | ported | as-is | `3d5c55d` | updatesizehints: base/inc/max/min clamped with `MAX(0, ..)`, aspect only with positive min_aspect.x and max_aspect.y - dwm's hunk unchanged. In dwmc undefined behaviour: the repro's base_width near INT_MIN overflowed applysizehints' `*w -= c->basew` (UBSan, verified in Xvfb); geometry now as dwmr's. |
| 7 | 2026-12-05 | `0884371` | own | housekeeping | update upstream sync ledger | skipped - | skipped | as-is | - | housekeeping (follows dwmr): dwm's sync ledger. |
| 8 | 2026-12-05 | `5137958` | suckless | code | ignore malformed ConfigureNotify with width or height <= 0 | ported 39f8e09 | ported | as-is | `11954da` | configurenotify: return early for a root ConfigureNotify with width or height <= 0 - dwm's hunk unchanged. In dwmc a crash too without Xinerama (bar resized to width 0 -> fatal BadValue), verified in Xvfb with the commit's repro, same result as the non-Xinerama dwmr. |
| 9 | 2026-12-05 | `e6739b5` | own | housekeeping | update upstream sync ledger | skipped - | skipped | as-is | - | housekeeping (follows dwmr): dwm's sync ledger. |
| 10 | 2026-12-05 | `26b2d3a` | suckless | code | properly NUL terminate ltsymbol | skipped - | skipped | as-is | - | already in dwmc (arrangemon, createmon): `ltsymbol` is filled with `truncate_utf8(.., sizeof m->ltsymbol)`, which always writes the terminator (dwmr: not applicable (rust)). |
| 11 | 2026-12-05 | `1bec41a` | own | housekeeping | update upstream sync ledger | skipped - | skipped | as-is | - | housekeeping (follows dwmr): dwm's sync ledger. |
| 12 | 2026-12-05 | `92becfc` | suckless | code | fix a possible memory leak if a list is empty for XmbTextPropertyToTextList | ported f434e4f | skipped | needed | - | already in dwmc (gettextprop, since the port 6537c5a): `XFreeStringList` whenever `XmbTextPropertyToTextList` succeeds with a non-NULL list, copy only when `n > 0` - the shape dwmr's commit arrives at; nothing to change. |
| 13 | 2026-12-05 | `b920675` | own | housekeeping | update upstream sync ledger | skipped - | skipped | as-is | - | housekeeping (follows dwmr): dwm's sync ledger. |
| 14 | 2026-12-05 | `fc13f34` | suckless | code | check return value of XGetModifierMapping | skipped - | skipped | as-is | - | already in dwmr (follows dwmr): dwmc's updatenumlockmask returns when `XGetModifierMapping` gives NULL too, since the port. |
| 15 | 2026-12-05 | `9317eb9` | own | housekeeping | update upstream sync ledger | skipped - | skipped | as-is | - | housekeeping (follows dwmr): dwm's sync ledger. |
| 16 | 2026-12-05 | `e225308` | suckless | code | print an error if fork failed (resource / process limits) | ported a410f22 | ported | as-is | `99d5ee9` | spawn: `fork()` returning -1 prints `dwmc: fork failed: <strerror> (os error <n>)` and returns - dwmr's message (Rust's `io::Error` adds the os error, like dwmc's `die()`), not dwm's bare strerror; verified in Xvfb with RLIMIT_NPROC lowered, same line as dwmr. |
| 17 | 2026-12-05 | `bda91c5` | own | housekeeping | update upstream sync ledger | skipped - | skipped | as-is | - | housekeeping (follows dwmr): dwm's sync ledger. |
| 18 | 2026-12-05 | `8bb73be` | suckless | code | support spawning dmenu with more than 10 monitors | skipped - | ported | needed | `3aac9f2` | Parity gap: dwmr skipped it as already in dwmr (spawn writes the monitor number as a string), but dwmc kept dwm's `dmenumon[2]`, so `snprintf` cut "10" to "1". `dmenumon[8]` in config.def.h, config/config.h and the user's config (identical to the shipped one); spawn already used `snprintf`. Verified in Xvfb with 11 heads: `-m 10` like dwmr. |
| 19 | 2026-12-05 | `c4a5ec2` | own | housekeeping | update upstream sync ledger | skipped - | skipped | as-is | - | housekeeping (follows dwmr): dwm's sync ledger. |
| 20 | 2026-12-05 | `583a078` | suckless | code | setlayout: NUL terminate ltsymbol | skipped - | skipped | as-is | - | already in dwmc (setlayout): `truncate_utf8(selmon->ltsymbol, .., sizeof selmon->ltsymbol)` always terminates (dwmr: not applicable (rust)). |
| 21 | 2026-12-05 | `8f71e48` | own | housekeeping | update upstream sync ledger | skipped - | skipped | as-is | - | housekeeping (follows dwmr): dwm's sync ledger. |
| 22 | 2026-12-05 | `cf3e00e` | suckless | code | replace strncpy with snprintf() | skipped - | skipped | as-is | - | already in dwmc: no `strncpy` left - arrangemon/createmon/setlayout and gettextprop copy with `truncate_utf8` (snprintf-like, terminated, no padding, cut at a UTF-8 boundary as dwmr does), and gettextprop clears `text` up front (dwmr: not applicable (rust)). |
| 23 | 2026-12-05 | `1f871ba` | own | housekeeping | update upstream sync ledger | skipped - | skipped | as-is | - | housekeeping (follows dwmr): dwm's sync ledger. |

## Special handling

- Row 12, `92becfc` (fix a possible memory leak if a list is empty for XmbTextPropertyToTextList):
  `needed`. dwmr ported it (f434e4f); dwmc skips it as `already in dwmc`, because dwmc's
  gettextprop has freed the list whenever `XmbTextPropertyToTextList` succeeds since the port
  (6537c5a) - a C-only leak fix made then, when dwmr still leaked like dwm. Since f434e4f both
  behave the same.
- Row 18, `8bb73be` (support spawning dmenu with more than 10 monitors): `needed`. dwmr skipped
  it as `already in dwmr` - its spawn puts `selmon.num.to_string()` after `-m`, so any monitor
  number fits. dwmc still had dwm's `static char dmenumon[2]`, where spawn's `snprintf` cut
  monitor 10 to `1`: a parity gap, closed by porting dwm's `dmenumon[8]` (config.def.h,
  config/config.h, `~/.config/dwmc/config.h`). dwmc commit 3aac9f2, no dwmr commit.

## Flagged

None yet.

## Open questions

None yet.
