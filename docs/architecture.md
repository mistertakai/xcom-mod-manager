# Mod Manager (MM): Architecture

**Status:** first draft, for discussion
**Related:** [requirements.md](requirements.md), [ux-prototype.html](ux-prototype.html)

This document proposes how MM is built. It follows the priorities in the requirements: **security first**, then campaign safety, then a working setup. Decisions that still need a prototype or a check are marked **Spike**.

## 1. Guiding principles

1. **Mod files are hostile until checked.** MM never runs, opens with another program, or follows links from a mod folder. Every parser has size limits and is fuzz-tested.
2. **Least privilege.** MM can reach only the game folder, the Steam mod folders and its own data. When packaged as a Flatpak, the sandbox enforces this.
3. **Pure core, thin edges.** All rules (dependencies, conflicts, security verdicts, pre-launch checks) live in a core library with no I/O and no UI. They can be tested without Steam or the game installed.
4. **Content-addressed and verifiable.** A mod version is identified by the hash of its files. Snapshots, update reviews and campaign links all build on that.
5. **The UI never waits.** Work that touches the network, Steam or the disk runs in the background and reports back with messages (NFR-02).
6. **No `unsafe` code** except in the one crate that talks to Steam's C library.

## 2. Overview

```mermaid
flowchart TB
    subgraph app["mm-app (GUI)"]
        UI[Views and dialogs]
    end
    subgraph cli["mm-cli"]
        CLI[Command line]
    end

    subgraph services["Services (async, I/O)"]
        SCAN[mm-scan<br/>security scanner]
        STORE[mm-store<br/>database + snapshot store]
        STEAM[mm-steam<br/>Workshop access]
        GAME[mm-game<br/>game files, ini, saves, launch]
        LISTS[mm-lists<br/>signed mod lists]
    end

    CORE[mm-core<br/>domain model and rules<br/>no I/O]

    UI --> services
    CLI --> services
    services --> CORE
    UI --> CORE
```

MM is a Cargo **workspace**: one repository with several crates (Rust's word for a library or program, roughly a Maven module).

| Crate | Responsibility | Main dependencies (proposed) |
|---|---|---|
| `mm-core` | Domain model, dependency graph, conflict detection, pre-launch check, evidence model. Pure functions, no I/O. | `petgraph`, `serde` |
| `mm-scan` | Security scanner: walks a mod folder without following links, identifies file types from their content, applies the block rules. | `cap-std`, `infer`, `blake3` |
| `mm-store` | MM's own data: database, file manifests, content-addressed snapshot store, backups. | `rusqlite`, `blake3` |
| `mm-steam` | Workshop details, ratings, required items, subscribe and unsubscribe, download state. | `steamworks` (Steamworks SDK), `reqwest` + `rustls` (web API fallback) |
| `mm-game` | Finds Steam libraries and the game, reads and writes the game's ini files, reads saves, launches the game. | `keyvalues-parser` (Steam's VDF), own ini code |
| `mm-lists` | Mod list format, signature check, fetching and updating lists, trusted curators. | `minisign-verify`, `toml` |
| `mm-app` | Graphical interface. | See section 8 |
| `mm-cli` | Command-line interface for scripting, testing and debugging. | `clap` |

The CLI is cheap to add once the services exist. It makes every feature testable without the GUI, and helps while learning Rust.

## 3. Domain model (`mm-core`)

```mermaid
classDiagram
    class Mod {
        ModId id
        WorkshopId? workshop_id
        Source source
        Author author
    }
    class ModVersion {
        ManifestHash hash
        Manifest files
        ScanVerdict verdict
        DateTime first_seen
    }
    class Dependency {
        DepSource source
        bool ignored
    }
    class Setup {
        List~ModVersionRef~ active
    }
    class Profile {
        String name
        Setup setup
    }
    class Campaign {
        CampaignId id
        Setup setup
        FreezeState frozen
        List~SaveRef~ saves
    }
    class ModList {
        String name
        Curator curator
        Signature signature
        List~ModRef~ entries
    }
    Mod "1" --> "*" ModVersion
    Mod "1" --> "*" Dependency : requires
    Setup "1" --> "*" ModVersion
    Profile --> Setup
    Campaign --> Setup
    ModList --> "*" Mod
```

Key types:

- **`ModId`**: the name of the `.XComMod` file. Dependencies are matched by `ModId` *or* `WorkshopId`, so a hand-installed copy counts (US-02 AC4).
- **`Manifest`**: a sorted list of `(relative path, size, file kind, BLAKE3 hash)`. Its own hash, the `ManifestHash`, identifies a `ModVersion`.
- **`DepSource`**: where a dependency comes from: `WorkshopRequiredItem`, `HighlanderRequired`, `HighlanderIncompatible`, `ScriptImport` (a compiled script uses another mod's package, see S9) or `ModList`.
- **`Evidence`**: what MM knows about a mod, grouped as `Checked`, `Declared`, `Vouched` and `Experienced` (US-01 AC5). There is deliberately **no** `is_safe: bool`.
- **`ModState`**: a set of flags, as in AML (`bitflags` crate): `Blocked`, `MissingDependencies`, `Conflict`, `UpdatePending`, `UpdateNeedsReview`, `NotInstalled`, and so on.

### 3.1 Pre-launch check

The pre-launch check is one pure function:

```rust
fn check(setup: &Setup, world: &World) -> CheckReport
```

`World` is a read-only snapshot of everything MM knows. `CheckReport` holds findings, each with a severity:

| Severity | Examples | Launch |
|---|---|---|
| `Blocker` | Blocked mod in the setup; snapshot failed its integrity check | Impossible |
| `Problem` | Missing dependency; Highlander-declared incompatibility; class-override conflict | After explicit confirmation |
| `Warning` | Unreviewed update; unknown file types; low rating | Allowed |
| `Info` | Changes since the campaign was last played | Allowed |

Because `check` has no I/O, it is easy to test with many example setups, including ones built by property-based tests (`proptest`).

### 3.2 Dependency resolution

- Build a directed graph (`petgraph`) from all dependencies of all known mods. Ignored dependencies are left out.
- Resolve the whole chain, not just direct dependencies (US-01 AC3). Report cycles instead of looping.
- Dependencies are always replaced with the latest data from Steam, even when that list is empty. This fixes the stale-list bug found in AML.
- Enabling a mod computes the set of mods that need to be switched on with it, for the UI to confirm (US-02).

## 4. Security architecture

### 4.1 Threats

| # | Threat | Where | Countermeasure |
|---|---|---|---|
| T1 | A mod contains a program or script that the player or Proton runs | Mod folder | Scanner blocks it (US-50). MM never executes mod files. |
| T2 | A mod contains a link to `~/.ssh` or another file outside its folder | Mod folder | Scanner never follows links and blocks any link. All file access goes through `cap-std`, so paths can't escape their base folder. |
| T3 | A trusted author's account is hijacked and pushes a harmful update | Workshop | Every new version is scanned again, and its manifest is compared with the last one (US-51). |
| T4 | A forged or altered mod list | Network | Lists must carry a valid minisign signature from a curator the player trusts (US-52). |
| T5 | A crafted file crashes MM or makes it hang (huge ini, deeply nested data, broken save) | Parsers | Size and depth limits, no recursion on untrusted data, fuzz tests (`cargo-fuzz`) for every parser. |
| T6 | A frozen snapshot is changed on disk | MM's data | Every file is checked against its manifest before launch (US-61 AC3). Snapshot files are read-only. |
| T7 | A compromised Rust dependency | Build | `cargo-deny` and `cargo-audit` in CI, few dependencies, `Cargo.lock` committed, dependency updates reviewed. |
| T8 | A Windows program under Proton reads the home folder | Proton | Out of MM's direct control. See Q9 and **Spike S5**. |

### 4.2 The scanner (`mm-scan`)

```mermaid
flowchart LR
    A[Mod folder] --> B[Walk folder<br/>no link following]
    B --> C{Each entry}
    C -->|link| X[Block]
    C -->|executable bit| X
    C -->|file| D[Read first bytes<br/>identify by content]
    D -->|PE / ELF / Mach-O / script / shortcut| X
    D -->|known mod type| OK[Allow]
    D -->|archive / document / unknown| W[Warn]
    OK --> M[Add to manifest<br/>BLAKE3 hash]
    W --> M
    X --> M
    M --> V[ScanVerdict]
```

- **Rules are data, not code.** The block, warn and allow rules live in a versioned rule file signed by the project. MM can update it without a new release (NFR-11).
- **The extension doesn't count for blocking.** A `.ini` file whose content starts with an ELF header is blocked.
- **Results are cached** by file hash, so only new or changed files are scanned again.
- **Scanning is part of import.** A mod has no verdict until it has been scanned, and an unscanned mod can't be switched on.

### 4.3 Sandbox and packaging

- **Flatpak first.** Permissions are limited to:
  - Steam's library folders, read-only where possible
  - the game's config and save folders, under the Proton prefix or the native game's folder
  - MM's own data folder

  There is no general home-folder access, and network access is used only for Steam and mod lists.
- **AppImage or native package** as a second option, without the Flatpak sandbox. MM's own path restrictions still apply.
- **Spike S6:** check exactly which folders a Flatpak MM needs on a desktop and on the Steam Deck, including Steam itself installed as a Flatpak.

## 5. Campaigns and snapshots (`mm-store`, `mm-game`)

### 5.1 Content-addressed store

```
~/.local/share/mm/
├── mm.sqlite3            database: mods, versions, manifests, campaigns, profiles, trusted curators
├── objects/ab/cdef…      file contents, named by BLAKE3 hash, read-only, stored once
├── snapshots/<manifest>/ a mod version rebuilt from objects (copies or reflinks)
├── backups/              game ini files before each change
└── rules/                current security rules + signature
```

- Each file is stored once, however many mod versions or campaigns use it (US-61 AC2).
- On file systems that support it (Btrfs, XFS), snapshot folders use **reflinks**, which take no extra space. Elsewhere they are plain copies. Hard links are avoided: changing a hard-linked file would also change the stored copy.
- Snapshots no campaign uses any more are removed after the player confirms (US-61 AC6).

### 5.2 Linking saves to campaigns

- `mm-game` reads the header of each save file to find the mods it used. The game seems to store this, because it warns about missing mods when loading a save. **Spike S2** confirms the format (Q10).
- Saves are grouped into campaigns. Each campaign records the `Setup` it was last played with.
- Before launch, the pre-launch check compares the campaign's setup with the current one (US-60).

### 5.3 Launching a frozen campaign

The game decides which mods to load from two config settings:

- the active mod list (`ActiveMods` in `XComModOptions.ini`)
- the folders it searches for mods (`ModRootDirs` in `XComEngine.ini`)

To launch a frozen campaign, MM would:

1. Back up both files (NFR-05).
2. Set the search folders to the campaign's snapshot folder. Under Proton, paths are written in Windows form (`Z:\home\…`).
3. Write the active mod list from the campaign's setup.
4. Verify every snapshot against its manifest.
5. Launch through Steam (`steam -applaunch 268500 …`).

**Spike S1 (highest risk):** the game may also load subscribed Workshop mods directly through Steam, whatever the search folders say. If so, a Workshop copy and a snapshot copy of the same mod would clash. The spike checks this and finds the cleanest way to make the game use only the snapshot.

## 6. Steam access (`mm-steam`)

```rust
trait Workshop {
    async fn details(&self, ids: &[WorkshopId]) -> Result<Vec<ItemDetails>>; // title, author, ratings, required items
    async fn subscribe(&self, id: WorkshopId) -> Result<()>;
    async fn unsubscribe(&self, id: WorkshopId) -> Result<()>;
    fn download_state(&self, id: WorkshopId) -> DownloadState;
}
```

- **Main implementation:** the Steamworks SDK through the `steamworks` crate. It can do everything, including ratings and required items, but needs Steam running.
- **Fallback:** Steam's public web API over HTTPS. It is read-only, so MM keeps working when Steam isn't running (NFR-06). Whether it provides ratings without an API key is **Spike S3** (Q11).
- Results are cached in the database with a timestamp, so MM works offline and can show "as of" times.
- **Spike S4:** when MM connects to Steam as XCOM 2 (app 268500), Steam may show the player as "in game". That may interfere with launching the real game. AML had to deal with this; check how, and whether MM should disconnect from Steam before launch.

## 7. Mod lists (`mm-lists`)

A mod list is a TOML file plus a detached minisign signature:

```toml
format = 1
name = "QoL Essentials"
curator = "example-curator"
theme = ["quality-of-life", "ui"]
tested_with = { highlander = "1.2x", game = "WotC" }
updated = 2026-12-01

[[mod]]
workshop_id = 1234567890
mod_id = "ExampleBetterSquadSelect"
note = "Needs the Highlander"
```

- Lists are fetched over HTTPS from a URL, for example a file in a git repository.
- The curator's public key is added once, when the player chooses to trust them (US-52).
- When a list changes, MM shows the difference and the player accepts or rejects it (US-10 AC3).
- **Steam Workshop Collections** could be imported as unsigned lists. They would count as "vouched" only if the player explicitly trusts the collection's author (Q2).

## 8. User interface (`mm-app`)

**Proposal:** GTK4 with libadwaita, using the `relm4` framework.

| Option | Pros | Cons |
|---|---|---|
| **GTK4 + libadwaita (relm4)** | Native on Linux; mature; layouts that adapt to the Steam Deck screen; good keyboard navigation; natural fit for Flatpak | GNOME look on KDE (the Steam Deck desktop); relm4 has a learning curve |
| Slint | Declarative UI language; good touch and keyboard support; small | Smaller ecosystem; GPLv3 or commercial license (fine for us) |
| iced | Pure Rust; Elm-style architecture, easy to test | Still changing between versions; weaker accessibility |
| Tauri (web UI) | The HTML prototype could become the real UI | Ships a web engine; more to secure; less native |

On the Steam Deck in Game Mode, Steam Input can map the controller to keyboard and mouse. A UI with full keyboard navigation therefore works with the controller. **Spike S7:** confirm this with a small GTK4 window on a Deck.

**Structure:** the UI follows a message-passing ("Elm") pattern. Views send messages such as `EnableMod(id)` to a background worker. The worker calls the services and sends back events such as `ModEnabled` or `CheckReportReady`. The UI thread never waits on I/O.

## 9. Cross-cutting concerns

| Topic | Approach |
|---|---|
| Async | `tokio` runtime in services. `mm-core` stays synchronous and pure. |
| Errors | `thiserror` for library error types, `anyhow` in the binaries. No panics on bad input. |
| Logging | `tracing`, written to a rotating file. Paths in the home folder are shortened to `~` so logs can be shared in bug reports (US-21). |
| Config and data | XDG folders (`~/.config/mm`, `~/.local/share/mm`) through the `directories` crate. |
| Database | SQLite, with migrations at startup. |
| Writing game files | Write to a temporary file, flush it to disk, then rename it over the original, so a crash never leaves a half-written ini file. Back up the original first. |
| AML import | Read AML's JSON settings file into the domain model (US-40). |
| Testing | Unit tests in `mm-core`; fixture mod folders for `mm-scan` (including hostile ones); fuzzing for parsers; end-to-end tests through `mm-cli`. |
| CI | `cargo fmt`, `clippy`, tests, `cargo-deny`, `cargo-audit`, and Flatpak builds. |

## 10. Spikes (things to prove early)

| ID | Question | Why it matters |
|---|---|---|
| S1 | Can the game be made to load mods only from a snapshot folder, ignoring subscribed Workshop copies? | Frozen campaigns (US-61) depend on it. |
| S2 | What is the save file format, and does it list the mods used? | Linking saves to campaigns (US-60). |
| S3 | Does the public web API give ratings and required items without an API key? | Offline and fallback mode (NFR-06, US-14). |
| S4 | Does connecting to Steamworks as app 268500 interfere with launching the game? | Launching (US-31). |
| S5 | Can the game run under Proton with less access to the home folder? | Threat T8, Q9. |
| S6 | Which Flatpak permissions are needed, on a desktop and on the Deck? | Least privilege (NFR-08). |
| S7 | Does a GTK4 UI work well with the Deck's controller in Game Mode? | UI choice (section 8). |
| S8 | Which file types do real War of the Chosen mods contain? Scan the 500 most popular. | Scanner rules (Q8): avoid false alarms. |
| S9 | Can MM read the import tables of XCOM 2's compiled `.u` packages, starting from UELib? | Dependencies proven by the code itself, and class overrides without relying on config lines. |

## 11. Suggested build order

1. **`mm-core` + `mm-scan` + `mm-cli`**: scan a mod folder and print a verdict and manifest. A small, useful first step that is also good for learning Rust.
2. **`mm-game`**: find the game and its mod folders, and read and write the active mod list with backups.
3. **`mm-store`**: database and manifests, then snapshots.
4. **`mm-steam`**: details, ratings and required items. Then the dependency graph and pre-launch check.
5. **Spikes S1 and S2**, then campaigns and freezing.
6. **`mm-app`**, following the UX prototype.
7. **`mm-lists`**, and AML import.

## 12. Sources and licences

MM reuses knowledge from other projects. This table records what comes from where, and on what terms. Code ported from another project keeps its copyright notice, and files based on it say what was changed.

| Source | Licence | What MM takes from it |
|---|---|---|
| [Alternative Mod Launcher](https://github.com/X2CommunityCore/xcom2-launcher) | GPLv3 | Conflict detection, duplicate handling, `.XComMod` parsing, the settings format for AML import |
| [Community Highlander](https://github.com/X2CommunityCore/X2WOTCCommunityHighlander) | MIT | The exact rules for required, incompatible, ignore and run-order declarations |
| [X2ModBuildCommon](https://github.com/X2CommunityCore/X2ModBuildCommon) | MIT | How mods are built: folder layout, file encodings |
| [UELib](https://github.com/EliotVU/Unreal-Library) | MIT | Unreal Engine package format, for reading import tables (S9) |
| XCOM 2 War of the Chosen SDK (Firaxis) | Proprietary | **Nothing is copied.** MM is written to read the same formats the game reads. SDK files are used only as a local test reference and never go into the repository. |
| [ModBuddy Extensions](https://github.com/SurferJay/ModBuddyExtensions) | GPLv3+ | Nothing yet. Parked until the project matures (see `todo.md`). |
