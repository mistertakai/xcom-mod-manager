# MVP development plan

The MVP is a **command-line** Mod Manager centred on dependency management. It uses every source of dependency information available. A GUI is the second milestone.

See [docs/requirements.md](docs/requirements.md) and [docs/architecture.md](docs/architecture.md).

## MVP scope

**In:**

- US-01 working setup, and US-02 dependencies handled for me, using every source:
  - Workshop Required Items
  - Highlander config: required, incompatible, ignore declarations and run order
  - `.XComMod` `publishedfileid` and Workshop folder names, to link mod IDs and Workshop IDs
  - matching by mod ID, so hand-installed copies count
  - imports in the compiled scripts (`.u` files), which prove a dependency (if experiment S9 succeeds)
- US-03 ignore a wrong dependency
- US-04 conflicts: class overrides and duplicate mod IDs
- US-13 subscribe to missing dependencies; unsubscribe with a warning listing the mods that need it
- US-14 Steam ratings, shown as information only
- US-31 launch under Proton, with ini backups (NFR-05) and atomic writes
- US-50 block unsafe mods

**Out for now:** GUI, campaigns and freezing, mod lists, update review, feedback tools, AML import, Steam Deck tuning.

## Testing rules (apply to every step)

- [ ] Every acceptance criterion has named tests, e.g. `us02_ac4_manual_copy_satisfies_dependency`
- [ ] Unit and property tests (`proptest`) in `mm-core`
- [ ] Hostile fixture mods for `mm-scan`, and fuzz targets (`cargo-fuzz`) for every parser
- [ ] CLI acceptance tests against fake game and Steam folders, so no real Steam is needed
- [ ] `docs/traceability.md` maps each MVP requirement to its tests; CI fails if a requirement has none

## Step 0: Experiments

- [ ] Highlander rules: read the Highlander source to find the exact format and checking rules for required, incompatible, ignore and run-order declarations. Find out whether the game checks them at startup. Port the rules to Rust, keeping the MIT copyright notice.
- [ ] S4: does connecting to Steamworks as app 268500 interfere with launching the game?
- [ ] S3: can the web API return required items and ratings without Steam running?
- [ ] S8: scan popular mods' file types to tune the scanner rules and avoid false alarms. Start from the folder layout ModBuddy produces: `.XComMod`, `Config/`, `Localization/`, `Script/*.u`, `Content/*.upk`, `Src/`, `ModPreview.jpg`, and `CookedPCConsole/` for mods like the Highlander.
- [ ] S9: read the import tables of XCOM 2's compiled `.u` script packages, starting from UELib (MIT). Can we reliably list the packages a mod's scripts use, and the classes it defines and extends?
- [ ] Install the WotC SDK on the SteamOS machine as a local test reference: the game's default config files and scripts. It must never go into the repo.
- [ ] Write the findings into `docs/architecture.md`, and adjust this plan

## Step 1: Workspace and `mm-core`

- [ ] Cargo workspace, `Cargo.lock` committed, `#![forbid(unsafe_code)]`
- [ ] CI: `cargo fmt`, `clippy`, tests, `cargo-deny`, `cargo-audit`
- [ ] Domain model: `Mod`, `ModId`, `WorkshopId`, `Dependency` with its source, `ModState` flags
- [ ] Linking mod IDs and Workshop IDs, including Workshop IDs not yet linked to a mod ID
- [ ] "Proven by the compiled script" as a dependency source: confirms listed dependencies and reveals hidden ones (needs S9)
- [ ] Rules for combining dependency sources (see "Decisions to make")
- [ ] Dependency graph: resolve the whole chain, report cycles, work out which mods to switch on together
- [ ] Ignored dependencies (US-03)
- [ ] Conflict detection: class overrides, duplicate mod IDs (US-04)
- [ ] Pre-launch check, returning blockers, problems, warnings and info (US-01)

## Step 2: `mm-scan`

- [ ] Walk mod folders with `cap-std`, never following links
- [ ] Identify files by content; block, warn or allow according to a rules file
- [ ] Manifest with BLAKE3 hashes; verdicts cached by file hash
- [ ] Hostile fixtures: ELF or PE files with harmless names, links, executable bits, odd paths

## Step 3: `mm-game`

- [ ] Find Steam libraries (`libraryfolders.vdf`), the game, the Workshop folder and the Proton config folder
- [ ] Also scan the game's own `XComGame/Mods` folder, where ModBuddy puts locally built mods. A local build and its Workshop version share a mod ID, so test the duplicate case (US-04 AC3).
- [ ] Parse `.XComMod` files, with tests for their loose multi-line values (see AML's `ModInfo.cs`)
- [ ] Parse Highlander ini declarations, with size and depth limits
- [ ] Read ini and localization files as UTF-16 or UTF-8, with or without a byte-order mark
- [ ] Optional tests against the SDK's default config files, which run only when the SDK is installed locally
- [ ] Read the import tables of `.u` packages (if S9 succeeds); fuzz this parser like every other
- [ ] Read and write the active mod list; back up first, write atomically, use Windows-style paths under Proton

## Step 4: `mm-steam` and `mm-store`

- [ ] `Workshop` trait, with a Steamworks implementation and a fake for tests
- [ ] Details, required items and ratings in batches; subscribe, unsubscribe, download state
- [ ] SQLite cache with timestamps, so MM works offline (NFR-06)
- [ ] Always replace dependency lists with Steam's latest answer, even when it's empty (fixes the AML bug)

## Step 5: `mm-cli`, end to end

- [ ] `mm list`: mods with their state and evidence
- [ ] `mm scan`: security verdicts and manifests
- [ ] `mm deps <mod>`: what it needs and what needs it, with the source of each dependency
- [ ] `mm enable <mod>`: switch it on together with its dependencies, after confirming
- [ ] `mm disable <mod>`, `mm ignore-dep <mod> <dep>`
- [ ] `mm get-missing`: subscribe to missing dependencies, after confirming
- [ ] `mm check`: the pre-launch check
- [ ] `mm launch`: check, back up, write the ini files, launch through Steam
- [ ] **Milestone:** a real WotC setup checked and launched from the command line

## Decisions to make

- [ ] **Combining dependency sources.** Proposal under discussion:
  - Combine all sources and record where each dependency came from. Don't rank them.
  - A dependency listed only on the Workshop page is still a problem, but labelled "Workshop page only", with an easy ignore.
  - Highlander "incompatible" is a problem unless the other mod declares it ignores it.
  - Contradictions between mods are shown, naming every mod involved.
  - Order of precedence: the security block, then the player's ignore, then all sources together.
  - Match the Highlander's own rules exactly, once the Step 0 experiment has confirmed them.
  - Where does "proven by the compiled script" fit? Proposal: it confirms a dependency, and a hidden one it finds counts as a problem.

## Next milestone (after the MVP)

- [ ] GTK4 GUI following `docs/ux-prototype.html`
- [ ] Campaigns and freezing (US-60, US-61), update review (US-51)
- [ ] Signed mod lists (US-10, US-52)

## Revisit later

- [ ] [SurferJay/ModBuddyExtensions](https://github.com/SurferJay/ModBuddyExtensions): its Config Colouring documents which ini lines the game skips or misreads. Possibly useful for MM's ini parser and tests. Too new to rely on (created 2026-12-07); check again once it has matured.
