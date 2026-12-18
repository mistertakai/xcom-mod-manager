# Mod Manager (MM): Requirements

**Status:** draft
**Scope:** XCOM 2: War of the Chosen on Linux

## 1. Purpose

The Mod Manager (MM) lets a player put together, check and launch a modded XCOM 2: War of the Chosen setup on Linux. It replaces the game's default launcher. It builds on the ideas of the Alternative Mod Launcher (AML) but is a separate tool written for Linux only.

These requirements are written from the player's point of view. They describe what the player wants to do and achieve, not how MM works internally.

## 2. Scope

**In scope**

- XCOM 2 with the War of the Chosen expansion
- Linux (x86_64) desktops and the Steam Deck
- Mods from the Steam Workshop and mods installed by hand

**Out of scope**

- Windows and macOS
- XCOM 2 without War of the Chosen, and XCOM: Chimera Squad
- Making or publishing mods

## 3. Terms

| Term | Meaning |
|---|---|
| **Mod** | A folder with exactly one `.XComMod` file. Its **mod ID** is the name of that file. |
| **Workshop ID** | The number of the mod's page on the Steam Workshop, if it has one. |
| **Dependency** | A mod that another mod needs in order to work. On the Workshop these are listed as "Required Items". |
| **Mod list** | A named, shareable set of mods with a theme, such as "UI improvements" or "Quality of life fixes". |
| **Profile** | The player's own saved selection of active mods, for example one per campaign. |
| **Setup** | The mods that are switched on when the game is launched. |

## 4. User stories

Each story has an ID, the story itself, and acceptance criteria (AC) that make it testable.

### 4.1 A safe and working setup

**US-01: Only working mods.**
As a player, I want to use only mods that are tested and safe, with all their dependencies met, so that my campaign doesn't crash or break.

- AC1: Before launch, MM checks the setup and shows its result as **OK**, **warnings** or **problems**.
- AC2: A mod whose dependencies are missing, switched off or not installed counts as a problem. MM names the mods that are missing.
- AC3: Dependencies of dependencies are checked too, however deep the chain goes.
- AC4: I can launch with problems only after I explicitly confirm. I can't do it by accident.
- AC5: MM shows how much it knows about each mod's safety, for example "on a curated list", "conflict reported" or "unknown". See open question Q1.

**US-02: Dependencies handled for me.**
As a player, when I switch on a mod, I want its dependencies switched on as well, so I don't have to hunt for them.

- AC1: When I switch on a mod, MM lists the dependencies it would switch on with it, and I can accept or cancel.
- AC2: A dependency that isn't installed can be subscribed to from inside MM.
- AC3: When I switch off or remove a mod that others need, MM tells me which mods are affected.
- AC4: A copy of the required mod installed by hand counts as meeting the dependency, as long as the mod ID matches.

**US-03: Ignore a wrong dependency.**
As a player, I want to mark a listed dependency as "not needed" for a particular mod, because authors sometimes list items that aren't really required.

- AC1: The choice is saved for that mod and that dependency only.
- AC2: MM shows ignored dependencies clearly, and I can undo the choice.

**US-04: Conflicts.**
As a player, I want to be warned when two active mods change the same part of the game in incompatible ways.

- AC1: MM detects class-override conflicts and duplicate mod IDs, as AML does.
- AC2: For each conflict, MM names the mods involved and explains the conflict in plain language.
- AC3: When two copies of the same mod are installed, I can choose which one to use.

**US-05: Stay up to date.**
As a player, I want to see which mods have updates pending, or have changed since my last session, so I'm not surprised mid-campaign.

- AC1: MM marks mods with a pending update and mods that changed since my last launch.
- AC2: I can read the mod's change notes before launching.
- AC3: MM warns me if a mod in my setup has been removed from the Workshop or hidden by its author.

### 4.2 Finding and getting mods

**US-10: Subscribe to themed mod lists.**
As a player, I want to subscribe to mod lists about one aspect of the game, such as UI, quality of life, balance or cosmetics (Pokemon, if someone made that), so I get a tested set without choosing each mod myself.

- AC1: I can browse lists by theme and see what each list contains before I subscribe.
- AC2: Subscribing installs every mod in the list and its dependencies, after I confirm the total download size.
- AC3: When the list's curator adds or removes mods, MM shows me the changes and lets me accept or reject them.
- AC4: I can subscribe to several lists at once. MM warns me when lists overlap or conflict.
- AC5: Unsubscribing from a list offers to remove the mods that only that list brought in.
- AC6: A list shows its curator, when it was last updated, and the game version it was tested with.

**US-11: Find single mods.**
As a player, I want to search for and subscribe to individual Workshop mods from inside MM.

- AC1: I can search by name, author and tag.
- AC2: Before I subscribe, MM shows the mod's dependencies and whether it is compatible with my current setup.

**US-12: Mods not on the Workshop.**
As a player, I want to add mods that I downloaded somewhere else, such as Nexus or GitHub.

- AC1: I can point MM at a folder and it finds every mod in it.
- AC2: Hand-installed mods take part in the dependency and conflict checks like any other mod.

**US-13: Remove mods cleanly.**
As a player, I want to unsubscribe from or delete a mod and know exactly what that affects.

- AC1: Unsubscribe keeps the mod in my history, so I can get it back later.
- AC2: Delete removes the files as well, after I confirm.
- AC3: Before removing, MM shows which of my other mods need this one.

### 4.3 Authors and feedback

**US-20: Know who made a mod.**
As a player, I want to see who wrote each mod, so I know whose work I'm using and can find more of it.

- AC1: Every mod shows its author's name and a link to their Workshop profile.
- AC2: I can list all the mods I have from one author.

**US-21: Give feedback.**
As a player, I want an easy way to give feedback to a mod's author, such as a bug report, a thank-you or a rating.

- AC1: From a mod, I can open its Workshop comments page, its bug-report channel if the author names one, and its rating page.
- AC2: For a bug report, MM can collect useful details: my setup, the MM version, and the relevant game log excerpt. I can review and edit them before I send anything.
- AC3: MM never sends data anywhere without my explicit action.

**US-22: Credit curators.**
As a player, I want to see who curated a mod list and be able to give them feedback too.

### 4.4 Organising and playing

**US-30: Profiles.**
As a player, I want to save and switch between setups, for example one per campaign, so I can come back to a campaign with exactly the mods it started with.

- AC1: I can save, rename, copy and delete profiles.
- AC2: When I load a profile with missing mods, MM offers to install them.
- AC3: I can export a profile and share it, and import someone else's.

**US-31: Launch the game.**
As a player, I want to launch the game from MM with my chosen mods and launch options.

- AC1: MM writes the game's active mod list and launches the game through Steam.
- AC2: It works with the game running under Proton (see Q3).
- AC3: It works on the Steam Deck in Game Mode, with a controller.

**US-32: Organise my mods.**
As a player, I want to sort, filter, tag and annotate my mods, so I can find my way around a large collection.

- AC1: I can filter by state (active, missing dependencies, conflict, update pending), category, tag, author and source.
- AC2: I can add my own notes to a mod.

**US-33: Edit mod settings.**
As a player, I want to view and change a mod's configuration files from MM, and reset them to their defaults.

### 4.5 Moving to MM

**US-40: Import from AML.**
As a player coming from AML on Windows, I want to import my AML settings (categories, notes, ignored dependencies and profiles), so I don't have to start again.

## 5. Quality requirements

| ID | Requirement |
|---|---|
| NFR-01 | **Linux only**: MM runs on current Linux distributions and on the Steam Deck. It supports both the native and the Flatpak Steam client. |
| NFR-02 | **Responsive**: the interface never freezes while MM talks to Steam or the network. |
| NFR-03 | **Safe by default**: MM never deletes files or unsubscribes from mods without my confirmation. |
| NFR-04 | **Privacy**: MM sends nothing to third parties without my explicit action. |
| NFR-05 | **Recoverable**: MM backs up the game's ini files before changing them, and I can restore them. |
| NFR-06 | **Offline**: when Steam or the network is unavailable, I can still manage and launch the mods I already have. |
| NFR-07 | **Open**: MM is licensed under GPLv3. |

## 6. Open questions

| ID | Question |
|---|---|
| Q1 | **What does "tested and safe" mean?** MM can check dependencies and conflicts on its own, but it can't decide whether a mod is safe. Options: curated lists, community reports of conflicts, Workshop ratings, or a known-incompatible list maintained by the community. Who keeps that data, and where does it live? |
| Q2 | **Where do mod lists come from?** Possible sources: Steam Workshop Collections (check whether they still work for XCOM 2), a file format of MM's own hosted in a git repository, or both. Who can curate, and how are lists reviewed? |
| Q3 | **Native game or Proton?** The native Linux version of the game and the Proton version keep their config files in different places. Support one or both? |
| Q4 | **How does MM talk to Steam?** The Steamworks library (needs Steam running, can subscribe and unsubscribe) or Steam's public web API (read-only)? |
| Q5 | **Feedback channel.** Is linking to the Workshop page enough, or should MM support other channels such as GitHub issues or Discord? |
| Q6 | **Mod load order.** Does run order matter for War of the Chosen mods, and should MM manage it? |
