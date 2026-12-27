# Privacy

AClinte is a Minecraft launcher. This page says what it does with your information, in
the state the code is in today. If the code changes, this page changes with it.

## What it does not do

- **No account.** There is no AClinte account, no email, no password.
- **No telemetry and no analytics.** Nothing counts your launches, your play time or the
  screens you open.
- **No personal data leaves your machine.** No name, no email, no IP address is sent to us.

## Crash reports

The launcher has a crash-reporting switch, and it is **on by default**. It sends a report
only when the launcher itself crashes, and the report is a stack trace plus the launcher
version and the Windows version - not your worlds, not your mods, not your files.

**As shipped today, nothing is actually sent.** Reporting needs a destination address, and
the builds published here are compiled without one. The switch is there for the day a
destination exists; until then the client starts, finds no address, and stops. When that
changes, this page will say where the reports go before a build is published.

To turn the switch off in any case: **Settings → Launcher → Crash reports**. The setting is
stored on your machine, and it stays off.

## What it downloads

The launcher fetches things in order to work, and a fetch sends nothing about you beyond
the request itself:

- Minecraft files, from Mojang's own servers, using the copy of the game you own.
- Mod files, from Modrinth and CurseForge, the same public downloads a browser would get.
- The list of performance mods AClinte installs, and the list of known crashes, from this
  repository.

None of these requests carry an account or an identifier from us.

## Uploading a log

When the game crashes, the crash window has an **Upload log** button. Pressing it sends that
log to [mclo.gs](https://mclo.gs), a public paste service, and gives you a link. It does
nothing unless you press it, and the log is the game's own log file.

## What is stored on your machine

- Your settings, in the launcher's own settings file.
- Your game instances, mods, worlds and logs, in the folders you chose.
- Nothing is uploaded from any of it.

## Contact

Questions, or a request about a crash report: open an issue at
<https://github.com/ahmohu123-ctrl/Aclinte/issues>.

---

AClinte is a fork of [OneLauncher](https://github.com/Polyfrost/OneLauncher), used under the
[GPL-3.0 licence](LICENSE).
