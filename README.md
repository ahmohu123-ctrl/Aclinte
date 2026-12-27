<div align="center">

<img src="docs/banner.png" alt="AClinte" width="100%" />

# AClinte

A Minecraft launcher that sets the game up for you: one button, and the performance mods that fit your machine.

</div>

## What it does

- **It decides.** The first run picks the newest Minecraft version with Fabric, installs a short list of performance mods chosen for your graphics card, and puts one Play button in front of you. You are not asked to choose mods, Java flags or memory settings.
- **It brings your worlds.** If there is a `.minecraft` folder with worlds in it, the first run offers to copy them in, and names the world it found. Your own folder is left exactly as it is.
- **It says what it did.** Every jar that goes into your game is listed in [docs/performance-set.md](docs/performance-set.md) with one line saying why it is there. A graphics card below the line the fast renderer needs gets a smaller set, and the launcher says so rather than pretending.
- **It explains a crash.** When a game dies, the launcher reads the crash, names the mod involved and offers the fix as a button, not as a stack trace.

## Install

Windows: download the installer from [Releases](https://github.com/ahmohu123-ctrl/Aclinte/releases/latest) and run it. It installs for your user only, so it does not need an administrator password.

The builds are not code signed yet, so Windows shows "Windows protected your PC" the first time. Choose **More info**, then **Run anyway**. Signing is being arranged through SignPath Foundation - the [code signing policy](#code-signing-policy) is below.

What the launcher does with your information is on [PRIVACY.md](PRIVACY.md).

## Code signing policy

Free code signing provided by [SignPath.io](https://signpath.io/), certificate by [SignPath Foundation](https://signpath.org/).

AClinte has one maintainer, so one person holds all three roles today. This says so rather
than describing a team that does not exist yet:

- **Author** - writes and commits the code: AHMED Mohamed ([@ahmohu123-ctrl](https://github.com/ahmohu123-ctrl)).
- **Reviewer** - reviews changes before they are merged: the same person, because there is
  nobody else; a second reviewer joins before anyone else is given commit access.
- **Approver** - approves a build for signing: the same person.

Windows builds are signed only from the workflow in this repository, from a tagged commit,
never from a binary built elsewhere.

The application to SignPath Foundation is in and undecided. This section describes
the policy we follow, not a certificate we hold.

Privacy policy: [PRIVACY.md](PRIVACY.md).

## Status

Early. The first run, the performance setup and the crash assistant are the parts that exist; Focus Mode, Arabic and the rest are still being built.

---

AClinte is a fork of [OneLauncher](https://github.com/Polyfrost/OneLauncher) by Polyfrost. The launcher is their code, not ours: it is used under the [GPL-3.0 licence](LICENSE), it stays under that licence, and the source stays public here. What AClinte adds is its own first run, its own curated mod list, its own crash assistant and its own branding.
