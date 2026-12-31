# Changelog

## Unreleased

### `lidawake lock off` now means it

`lock off` stopped lidawake from locking the screen. It did not stop macOS.
With the lid shut, the `displaysleep` idle timer still fired after about five
minutes, and with "require password immediately after display is turned off" set,
the screen locked anyway (measured on macOS 27.3: lid shut 15:57:45, locked
16:02:54; lid shut 16:08:00, locked 16:13:08).

That matters for the network, not just for the unlock prompt. While the screen
is locked, macOS refuses to auto-join a Personal Hotspot; its Wi-Fi log says
`Screen is locked or Device sleeping` (error 45). So one dropped link could
leave the machine offline until somebody opened the lid.

With locking off, the daemon now holds a display assertion (`caffeinate -d`)
while the lid is shut and the hold is active. It is released when the lid opens,
when the hold is released (including at the battery threshold), or when the
daemon exits. No system lock or password setting is changed, and the default,
`lock on`, behaves exactly as before.

**The cost:** with `lock off`, the Mac stays unlocked for as long as the lid is
shut. Anyone who opens it lands on your desktop. Before this change, macOS
usually closed that gap by itself after a few minutes.

### What was measured

- Lid shut for more than ten hours without locking.
- Three times in one day the hotspot link dropped with the lid shut and the
  screen unlocked, and came back to the hotspot in 25 to 41 seconds without the
  lid being opened.

### What it does not fix

- Wi-Fi that stays associated but has no internet. In a 49-minute outage of
  that kind, macOS saw the hotspot and, in the minutes of log checked, never
  tried to join it.
- Every other outage. One lasted 46 minutes with the lid shut and the screen
  unlocked before the hotspot came back. The cause was not found.

### Corrected

v0.1.0 below says the `displaysleep` idle timer is inert while
`SleepDisabled=1`. On macOS 27.3 it is not: it fires after about five minutes.

## v0.2.0 — 2026-09-10

### Uplink keepalive

Keep Running kept the CPU going and quietly let the network die.

The machine stayed awake exactly as advertised. But on an iPhone Personal
Hotspot the link went down anyway, because iOS tears a hotspot down once it
stops seeing client traffic — and a closed lid produces exactly that silence.
Anything that needed the network stalled, and from the outside that is
indistinguishable from the machine having gone to sleep. Which is how it got
misdiagnosed for months: the obvious suspect is always the lid.

Four days of logs on the development machine, every network outage in them:

| Lid shut | Network down | Lid opened | Outage |
|---|---|---|---|
| 09-05 18:11 | 18:15 → 21:20 | 21:19 | 184 min |
| 09-06 12:27 | 18:13 → 20:34 | 20:33 | 141 min |
| 09-07 12:10 | 12:19 → 14:16, 15:32 → 17:13 | 17:13 | 218 min |
| 09-07 17:40 | 18:42 → 19:52 | — | 70 min |
| 09-08 10:20 | 10:26 → 10:41 | 10:41 | 15 min |

Five outages out of five began with the lid shut. None began with it open.
Four of the five ended within a minute of it opening — 12s, 5s, 0s, 19s.

The fix is one ICMP packet to the router every 30 seconds for as long as the
hold is active, which is enough to keep looking like a live client. On by
default; `lidawake keepalive off` turns it off, `lidawake keepalive 60` changes
the interval.

Every up↔down transition is now logged next to the lid events in
`~/.local/state/lidawake/lidawake.log`, which turns "was the network up while
it was shut?" into a lookup instead of an excavation. Two consecutive failed
pings before it counts as down — a single lost packet is ordinary on Wi-Fi, and
logging that as an outage would bury the signal.

### What was measured

Two days of ordinary use after the change — five lid-shut episodes, 14 hours
37 minutes of lid-shut time, 145 minutes of it offline:

| Lid shut | Duration | Network |
|---|---|---|
| 09-08 15:53 | 35 min | clean — one 36-second gap, a single lost ping |
| 09-09 09:58 | 85 min | down 83 min, back 2 seconds after the lid opened |
| 09-09 21:31 | 11h 28m | down 62 min, then recovered **with the lid still shut** and held for the next 10 hours |
| 09-10 10:14 | 9 min | clean |
| 09-10 10:25 | 36 min | clean |

The third row is the one that matters. In the five outages before the change,
the link came back when the lid opened and not before — four of the five within
a minute of opening it, never once on its own. Here it recovered while the lid
was still shut and then stayed up for ten hours. That is a change in behaviour,
not a better roll of the same dice.

During the 35-minute run an unrelated application on the same machine, which
logs a line every minute whenever it cannot reach the network, logged nothing at
all. In the outages above it logs for hours.

### What it does not fix

The one failure in that table logged `no default route` — no gateway at all,
rather than a gateway that stopped answering. You cannot ping your way out of
that, and the keepalive does not try.

That case is roaming, not the lid. The same `no default route` fired twice on
the same machine with the lid *open*, while its gateway moved from a phone
hotspot to one home network and then another. If you shut the lid and carry the
machine somewhere else, expect it to be offline until you open it again.

Also unchanged: a link that is simply unreliable. On one network the same week
it flapped 11 times in 40 minutes with the keepalive running throughout.
Keepalive stops an idle link from being reclaimed; it cannot make a bad link
good.

### Still not adopted

`kPMSetClamshellSleepState`, described under v0.1.0 below, is still not in. The
sudoers rule, the backlight dimming and the screen locking all remain.

## v0.1.0 — 2026-08-26

First tagged release. Everything below was verified by running it, not by
reading the code.

### What works

- Lid closed, machine keeps running. Verified: lid shut 535s, 114 heartbeat
  samples with no gap, zero Sleep/Wake events in macOS's own log.
- On lid close: saves the current brightness, locks the screen, sets the
  backlight to 0. On open: restores brightness within a second.
- A daemon holds or releases based on power state — on AC always, on battery
  above your reserve. It never expires, because it is a policy rather than a
  timer.
- `lidawake run -- CMD` holds only while a command runs, then restores and
  notifies. Survives SIGKILL: the daemon notices an abandoned wrapper and puts
  the mode back (verified, 2s).
- `lidtest` verifies the above with three independent lines of evidence and
  refuses to report success unless the lid was genuinely shut.
- `lidawake calibrate` measures peak draw, hibernate image size and disk
  throughput on your machine, and derives the battery floor from them.

### Known limitations — please read before installing

- **It needs root.** A `sudoers.d` rule grants passwordless `pmset -a
  disablesleep`. The rule is scoped to three exact commands and validated with
  `visudo -c` before installing, but it is still root.
- **Setting `SleepDisabled` also disables macOS's own display sleep.** Measured:
  51 seconds after the lid closed, every relevant assertion was clear and
  `displaysleep` was set to 1 minute, and the backlight was still on four
  minutes later. Both `pmset displaysleepnow` and the idle timer are inert in
  this state. The backlight dimming and screen locking in this tool exist only
  to repair that side effect — a side effect this tool causes.
- **Amphetamine does the same job without root, and does not cause that side
  effect.** Verified on the same machine: lid shut 660s, machine never slept,
  display turned off on its own after the normal 5-minute timer, screen locked.
  It is closed source and Mac App Store sandboxed. For most people it is
  probably the better choice, and this README would be dishonest not to say so.
- **Intel Macs are untested.** Developed on an M4 MacBook Air, macOS 26.
- **The 5% battery floor is a clamp, not a derived number.** The derivation
  gives about 1%; the clamp covers state-of-charge gauge error near empty,
  which the arithmetic does not model.
- **Unverified:** whether macOS's own critical-battery hibernate still fires
  while `SleepDisabled=1`. If it does not, the battery threshold is the only
  line of defence rather than a convenience.

### Being evaluated for the next release

`kPMSetClamshellSleepState` (selector 12 on `IOPMrootDomain`, from Apple's own
xnu sources) disables clamshell sleep specifically, **without root**, and
without touching display sleep. This is what Amphetamine uses; the mechanism is
open source at `x74353/CDMManager-Sample` (BSD-2-Clause, by Phil Dennis-Jordan).

If it holds up, the next release drops the sudoers rule, the backlight dimming
and the screen locking entirely — roughly half this tool exists to work around a
problem the right mechanism never creates. It is not adopted yet: a one-shot
call returned success and did nothing, because the setting appears to be tied to
the calling process. A process-held version compiles and runs but has not been
verified against a real lid close.
