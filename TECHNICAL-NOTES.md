# Technical notes

## Architecture

The detailed human-maintained references are [development](docs/DEVELOPMENT.md), [architecture/state and locks](docs/ARCHITECTURE.md), and [HTTP/WebSocket contracts](docs/API.md). The [2026-10-28 review](docs/QUALITY-REVIEW-2026-10-28.md) records the responsibility splits, concrete regressions and test limits; existing data layouts and the single-runtime model remain authoritative.

- React single-page interface built with Webpack and served by the Go binary
- Go backend using Gorilla Mux, SQLite/GORM, WebSocket status events and direct Factorio process control
- Persistent manager state under `/opt/fsm-data`
- Persistent Factorio saves, mods and configuration under `/opt/factorio`
- Production image built from source for `linux/amd64`

## Current fork behavior

- Server status is event-driven; background status updates do not replace open form state.
- Stable, experimental/latest and exact Factorio releases can be selected while the game server is stopped.
- The exact installed game version and selected release target survive container recreation.
- A combined Factorio mount retains the program tree; the split Unraid layout reinstalls the exact recorded official version after recreation and therefore needs download access at that point.
- Base Factorio and Space Age can be selected independently of the release channel.
- Named profiles switch the single stopped runtime between independent saves, mods, configuration, selected save, game mode and exact Factorio version.
- A persistent per-manager UI setting can start the active profile with its latest save after all persistent manager and profile state has initialized.
- Profiles own optional fixed checkpoints with manual, timed, last-player-left and clean-shutdown triggers, finite or unlimited retention, authenticated downloads and non-destructive restore.
- The authenticated application has one shared profile-context provider. Runtime pages display that context and declare whether each control mutates the active profile or manager-wide state.
- The New Game wizard is rendered only when the active profile's save API returns an empty list; profiles with saves expose their library and checkpoints without a competing creation workflow.
- New worlds are generated atomically by the installed Factorio binary. The same validated settings drive the final save and the official PNG previews for Nauvis and the enabled Space Age planets.
- Current-world map snapshots use Factorio's chart API in a disposable save/mod workspace and persist authenticated, profile-scoped PNGs without changing the playable save or mod state.
- Snapshot surfaces are grouped by their exported planet/platform identity; a manager-wide setting can skip platform surfaces before chart traversal so no platform PNG or entity-detail dataset is produced.
- Manager-wide automatic, manual-only and disabled modes are enforced before any isolated Factorio process starts; disabling generation retains existing read-only snapshot files.
- Automatic scheduling can optionally fail closed unless the live server's built-in RCON player count confirms that nobody is online; this occupancy check never blocks a manual trigger.
- The overview combines ephemeral live connected-player state with bounded player-time metadata from the most recent isolated snapshot; it does not present stale snapshot membership as current online state.
- New snapshots may persist bounded player-force entity footprints beside each surface image for a lazy browser Canvas overlay; older image-only snapshots remain valid.
- Mod Portal search, releases and dependency resolution are restricted to the active Factorio major/minor line.
- Required dependencies are selected automatically. Optional and recommended dependencies default to unselected; a persistent manager-wide preference can preselect them in new reviews, where every selection remains editable.
- Saved mod packs can add missing ZIP mods without replacing existing mods, enabled states or settings, or explicitly replace the entire mod set using the original workflow. Both operations require a stopped runtime.
- Visible mod startup settings are evaluated by the active profile's exact local Factorio engine and can be edited only by an administrator while the game process is fully stopped.
- Save-mod import asks Factorio itself for the save's current mod state in an isolated workspace instead of trusting creation-time `level-init.dat` metadata; downloads and activation remain staged and rollback-safe.
- UI version and source revision are visible in the navigation footer; the HTML entry point is cache-revalidated and uses versioned asset URLs.
- Uploads, archive paths, credentials and logs have bounded or redacted handling appropriate for an authenticated internal administration interface.
- SIGTERM stops new HTTP work and requests a clean Factorio shutdown within the container's three-minute grace period.

## Deliberate trade-offs

- The interface currently uses English only; a future multilingual implementation should use a complete message catalogue instead of mixing languages in individual views.
- Frontend component tests cover pure helpers, the actual profile provider, save-upload guards, API errors, route failures and WebSocket lifecycle through isolated adapters. The browser matrix exercises the production UI with synthetic API data; it does not claim to test a real game engine.
- Tailwind 4 processes plain CSS with its PostCSS plugin. Webpack extracts and minifies styles; no Sass preprocessing is needed. Supported browsers meet Tailwind's baseline: Chrome 111+, Safari 16.4+ or Firefox 128+.
- Authentication and navigation load first; management pages use content-hashed asynchronous chunks. A failed page retains the navigation shell and offers an explicit reload. No automatic refresh discards open work after a container update.
- The disposable container matrix exercises two exact engine/mode/storage scenarios, including live RCON checkpoints, settings evaluation, autostart and recreation. It uses generated test data and no Mod Portal credentials; authenticated downloads and arbitrary third-party mods remain outside that matrix. See [Contributing](CONTRIBUTING.md#disposable-real-engine-container-matrix).
- The manager should be exposed through a trusted internal network, VPN or a properly secured reverse proxy.
- Profiles intentionally duplicate their archived saves, mods and configuration below manager storage. This favors transparent rollback and simple recovery over deduplicated storage.

### Current-save map rendering

The New Game previews remain map-generation previews. The Overview's factory map is a separate snapshot pipeline backed by the chart pixels already stored in a completed save:

- the selected save is used while stopped; while Factorio is running, a newer completed `_autosave` is preferred;
- the ZIP is verified and copied to an ephemeral workspace before Factorio reads it;
- only enabled mod packages plus their settings are copied or hard-linked into that workspace, and the embedded `fsm-map-exporter` control script is enabled only in the temporary `mod-list.json`;
- an isolated Factorio config redirects `write-data` and `script-output` into the workspace while the installed headless binary loads the copied save in benchmark mode;
- the exporter reads `LuaForce.get_chunk_chart` RGB565 data for every charted surface, preserves `LuaSurface.platform.name` where available and calculates tile-level view bounds from persistent player-force entities; the Go backend validates, crops and converts the selected chart pixels to PNG without executing a graphical client;
- a successful result atomically replaces `/opt/fsm-data/map-snapshots/<profile-id>`; a failed run leaves the previous snapshot available.

Nothing from the temporary workspace is copied back into the profile. The playable save and active mod list therefore retain their original bytes, the server is neither stopped nor restarted, and the manager-only exporter cannot change the profile's Steam-achievement eligibility. Snapshot images and their API routes are authenticated. Manager-wide state stores the generation mode, interval, optional empty-server guard and platform inclusion preference beside other manager data.

This is intentionally a periodic static view rather than a live remote-map protocol. It avoids installing a permanent companion mod, a graphical/X/OpenGL runtime and a Wube account in the manager. Factorio 2.0.61 is the minimum supported release because that version introduced `LuaForce.get_chunk_chart`. Chart pixels contain one RGB565 map-color pixel per tile, so the viewer can show terrain, buildings and routes rather than only generated-chunk occupancy, but it cannot recreate the graphical client's sprites or higher-detail entity rendering. The image remains limited to chart data available to the player force in the copied save; unexplored chunks and non-chart map state are not reconstructed by parsing `level.dat`.

### Save-mod import

Factorio creates `level-init.dat` with a world and does not keep that creation-time header synchronized with later game-version or mod changes. Save-mod import therefore validates and copies the selected archive into an ephemeral workspace, gives the installed Factorio executable an empty temporary mod directory plus private `write-data`, and runs the official `--sync-mods` inspection there. Headless synchronization requires Mod Portal authentication when community archives are missing, so the workspace receives a minimal `player-data.json` containing the stored service username and user key. The account password is never retained or passed to Factorio, credentials never enter process arguments, and the complete private workspace is removed after inspection. The playable save, active mods and profile configuration are never passed into that workspace.

The manager validates the bounded generated `mod-list.json`, distinguishes enabled built-in features from save-required community mods whose archives are not present in the empty workspace, and only then enters the existing staged download and activation transaction. Factorio performs detection; the manager retains authenticated Mod Portal downloads, exact-version validation and rollback. A permanently unavailable exact release or an authenticated archive whose `info.json` identifies a different mod is omitted from the staged set and returned to the interface as a structured skip reason. Authentication, rate-limit, network, server, malformed-archive, validation and activation failures still abort the transaction and leave the previous mod directory and game mode unchanged.

Save import changes the selected mod set but preserves the active profile's existing `mod-settings.dat` byte for byte. Settings for newly imported mods remain absent and therefore resolve to the mod's Factorio default; settings for removed or temporarily unavailable mods remain as unknown entries so a later reinstall does not silently lose them.

### Mod startup settings

The editor treats Factorio's binary `mod-settings.dat` as the only source of truth. A bounded PropertyTree codec reads and rewrites supported node types while preserving unknown startup entries and the complete `runtime-global` and `runtime-per-user` branches. A missing file begins with an empty document for the active exact game version; malformed or unsupported files fail only the settings panel and do not block ordinary mod management.

Schema evaluation uses a disposable workspace:

- only the enabled active-profile mod packages, `mod-list.json` and candidate `mod-settings.dat` are copied or hard-linked into the workspace;
- an embedded manager-only exporter is added to that temporary mod list and the installed Factorio binary evaluates the complete settings stage, including dependency updates and final fixes;
- localized names and descriptions plus type, owner, default, current value, ordering and constraints are returned through bounded files under temporary `script-output`;
- neither the exporter nor any generated save or output is copied into the playable profile, and the workspace is removed after the operation.

GET and PATCH endpoints are administrator-only and `no-store`. The operation holds the profile, lifecycle, world-generation, map-snapshot and program-file guards so a profile switch, server start or binary replacement cannot race the engine check. A revision covers the profile identity, exact version, mod list, enabled mod contents and current settings; a changed revision rejects a stale form. Every requested value is type- and constraint-checked, the full candidate is evaluated again by Factorio, and only a matching result is committed through sibling-file atomic replacement with Windows rollback behavior. Child-process errors and setting values are never written to responses or manager logs.

Profiles copy the complete mods directory, so startup settings remain independent through clone, snapshot, activation and container recreation. Mod-pack creation intentionally snapshots `mod-settings.dat`. **Replace mods** activates those stored values with the pack; **Add to profile** preserves the active settings byte for byte and ignores incoming pack settings. Save-mod import follows the separate preservation rule above.

### Additive mod packs and download defaults

Pack previews and activation hold the profile-data and lifecycle locks. The manager reads regular ZIP mods, checks their metadata and the combined enabled dependency graph, and computes a revision from the active profile, exact Factorio version and the complete current/pack file state. Version conflicts, missing or disabled required dependencies, incompatible enabled mods and stale previews prevent activation. Existing mod-list entries, enabled flags, built-in game-mode choices and unknown settings are preserved. These are metadata checks, not execution of arbitrary mod Lua code.

Activation stages and backs up entries inside the active mods filesystem, swaps directory contents without replacing the mount point, validates the committed mod set and rolls back on failure. No-op merges do not rewrite data. Unpacked mod directories, symlinks and multiple archives for the same mod are rejected rather than resolved implicitly.

The optional/recommended default is stored atomically in `mod-portal-preferences.json` beside the bootstrap manager configuration, under `/opt/fsm-data` in the container. It is global, defaults to false when absent and can be changed by an administrator while Factorio is running. It applies only to the initial review's available optional/recommended dependencies; selected extras' required dependencies are resolved normally, but newly exposed optional integrations are not recursively selected. Manual replans and installation use explicit reviewed selections. An unresolvable default combination falls back to the basic review with a warning.

### Frontend dependency compatibility

The build uses [Tailwind 4's PostCSS integration](https://tailwindcss.com/docs/upgrade-guide), with the existing color and spacing configuration and explicit UI source directories. The stylesheet is ordinary CSS; legacy opacity utilities have been migrated to slash-opacity forms. A build regression compiles the actual stylesheet and checks the palette and responsive utilities.

The CSS loader uses `postcss-selector-parser` (overridden to `^7.2.1`); the PostCSS loader reads configuration through cosmiconfig and `js-yaml`. The lockfile tests check nested copies against the security fixes in [postcss-selector-parser 7.1.8](https://github.com/advisories/GHSA-67xj-gfww-g738) and [js-yaml 4.3.3](https://github.com/advisories/GHSA-2xrw-5p2q-h55j). Run `npm audit` **including development dependencies** after updating the lockfile. A production-only audit skips these parsers.

Tailwind and Node.js are not installed in the production runtime. Removing the old Tailwind/chokidar/micromatch chain eliminates the unpatched `braces` dependency ([GHSA-vfj7-8cjw-p6xm](https://github.com/advisories/GHSA-vfj7-8cjw-p6xm)); a lockfile regression prevents its accidental return.

The frontend container builder uses the [Node 24.24.0 security release](https://nodejs.org/en/blog/release/v24.24.0/). The production build uses the existing Webpack minimizer for both cssnano and Terser. In-process minification avoids the bundled worker serializer; removing the separate CSS plugin also removes the build-only `picomatch` path affected by [CVE-2026-112366](https://github.com/advisories/GHSA-fc5q-39xc-vjpf). Regression tests exercise `fast-uri` as resolved by AJV, check all locked URI-parser and standalone serializer copies, and guard against reintroducing vulnerable glob matching or worker serialization. The Axios Node adapter uses `follow-redirects` 1.16.2, including the cross-realm sensitive-header fix, covered by disposable loopback tests. The browser UI does not use that adapter.

The module, native release builds, CI and container builders use [Go 1.26.12](https://go.dev/doc/devel/release#go1.26.12) for the HTTP and multipart security fixes, including [bounded media type parsing](https://pkg.go.dev/vuln/GO-2026-7037) and [multipart header retention](https://pkg.go.dev/vuln/GO-2026-7039). The toolchain-alignment test guards against updating only the Docker pins. Use reachability-aware scanning on the pinned toolchain for each release; module advisories do not by themselves establish that the affected package is shipped.

## Server profiles

Profiles retain a single active Factorio process rather than starting parallel game servers:

- each profile owns its selected save, exact installed Factorio release and rolling target, base Factorio/Space Age mode, enabled-mod manifest, downloaded mods and Factorio configuration;
- switching is permitted only while Factorio is fully stopped;
- the active profile is snapshotted first, the target is staged and validated, and activation is rolled back as one operation if any version, mod or file step fails;
- manager users, manager configuration, portal credentials, RCON credentials and mod packs remain global and are never duplicated into profiles;
- the first manager start with profile support migrates the complete existing, unprofiled setup into an initial `Current setup` profile automatically and idempotently; no save or mod setup has to be converted by hand;
- choosing a profile does not start it automatically; start remains a separate explicit action.

The manifest and inactive archives are stored in `/opt/fsm-data/profiles`. During activation, replacements are staged inside each active saves/mods/config filesystem and only their contents are moved; Docker or Unraid mount points themselves are never renamed. Normal API requests hold a shared data lock so they cannot read or mutate those directories halfway through a switch. If the recorded exact Factorio version differs, its official headless archive is installed before the data activation and restored on rollback if a later step fails.

This design provides Vanilla, Space Age and large-modpack switching without extra ports, duplicate manager processes or several Factorio servers competing for memory and CPU. Parallel runtimes remain intentionally out of scope.

The one-runtime boundary is per manager process, not per Docker host. Independent containers can run concurrently when every container has unique published TCP/UDP ports and completely separate manager and game-data mounts. The package-global server state, WebSocket status, RCON connection, profile locks and release operations make multiple Factorio child processes inside one manager unsupported.

### Portable profile and mod backups

- The ZIP contract is independently versioned (`kind: factorio-server-control-profile-backup`, `format_version: 1`, root `backup.json`); the installed profile manifest stays on schema 1.
- Profile payloads are namespaced as `profiles/<source-id>/{saves,mods,config,checkpoints}`. Metadata includes the exact engine version, release target, selected save, built-in mods and checkpoint policy. Canonical configuration filenames are mapped to the destination's configured settings/admin paths.
- Export takes the exclusive profile gate and reads the active directories directly, so it cannot use a stale active snapshot. Import validates a private staging directory, assigns fresh IDs, writes inactive snapshots and commits the manifest only once all selected profiles are ready. Failure removes only newly allocated data. Existing active IDs, runtime state and manager configuration are never rewritten.
- Archives accept only portable relative paths and supported payload files, reject symlinks, case-colliding entries and file/directory collisions, and bound entries, expanded bytes, JSON and mod settings. Multipart data is removed on success and failure. Unknown format versions are rejected without migration.
- Profile server-settings authentication fields are scrubbed on export and import. Imports disable public/LAN listing and reuse destination-local network bindings and `config.ini`. No source host paths or manager secrets are included. Opaque saves and mod settings are not anonymized.
- Mod-only restore accepts the historical flat Download all layout (nested mod ZIPs plus `mod-list.json`/`mod-settings.dat`). It validates the set before the existing mount-safe directory-entry transaction and checks the expected active profile under lifecycle locking. It never renames a mounted directory or installs a Factorio release.
- Backup operations are administrator-only POST routes. Copy/export/restore requires a stopped runtime; there is no automatic game stop or start. Profiles and mod-only imports intentionally have separate previews and confirmation semantics.
- `GET /api/backups/limits` is administrator-only, read-only and non-cacheable; it exposes only the effective request cap and a safe file cap (request limit minus 68 KiB for multipart headers and the bounded selection JSON). Both backup upload flows recheck it before each POST. Oversized known-length requests are rejected before reading the body; unknown/chunked requests retain the bounded streaming reader. Existing `FSM_MAX_UPLOAD` defaults and the 16 GiB hard cap are unchanged. Transport failures during an actual upload point to connectivity, proxy limits and temporary storage, not a blanket manager-offline diagnosis.

### Profile-aware UI state

`ProfileProvider` loads the profile manifest once for the authenticated layout and exposes the active profile to all routed pages. Profile creation, activation, version changes, mode changes, save operations and mod refreshes explicitly refresh that shared state. The provider is presentation state only: backend locks and profile manifests remain authoritative, and an unavailable profile response is shown as an error context instead of silently treating data as global.

List requests are ordered by generation. A completed explicit mutation invalidates older refreshes, and only the current request may publish data, errors or loading state. Responses must contain unique profile IDs and their active profile. Late responses cannot revert the displayed profile after activation or update an unmounted provider. WebSocket callbacks similarly belong to one connection; callbacks from a replaced connection or logged-out session cannot publish state. Reconnect restores subscriptions but never replays console commands.

The sidebar and page context bar distinguish two scopes:

- **Active profile:** process controls, saves, checkpoints, downloaded mods, Factorio server settings, game settings, logs, console, executable version and Space Age mode.
- **Manager-wide:** profile library, manager users, reusable mod-pack definitions and manager-container autostart.

The save page uses the authoritative save list to choose between first-world setup and normal management. An empty active profile exposes generation and upload. A non-empty profile exposes its save library, selected-save marker, fixed checkpoints and an explicit route to create another profile. This keeps world generation out of established profiles without removing upload or checkpoint functionality.

Base-game profiles write explicit `false` entries for `elevated-rails`, `quality` and `space-age`. Factorio otherwise treats omitted built-in mods as defaults and can enable them while generating a world. Profile activation reapplies the complete recorded built-in-mod state after the profile directories are staged, preserving Factorio, Space Age and custom feature combinations independently of release changes.

### Fixed save checkpoints

Profiles own optional fixed checkpoints in addition to Factorio's rotating autosaves. These checkpoints are immutable archives with unique timestamped identities: an existing checkpoint is never reused or overwritten.

- configurable triggers are a running-time interval, the verified transition from at least one connected player to zero players, and a clean server stop; a manual action is always available;
- interval length and each event trigger can be enabled independently per profile;
- retention can keep every checkpoint or retain the newest configured number; with finite retention, the oldest checkpoint is removed only after the replacement archive has been created and verified successfully;
- live checkpoints use Factorio's own save operation through the ready RCON connection instead of copying a ZIP while Factorio may be writing it;
- a minimum cooldown coalesces overlapping automatic triggers, and persisted error state exposes failed archive writes instead of silently hiding a backup gap;
- restoring a checkpoint creates a new playable save from it, preserving the checkpoint itself unchanged.

Checkpoint state and archives are stored below `/opt/fsm-data/checkpoints/<profile-id>`, separate from active and inactive save directories. Profile switching therefore cannot move or overwrite them. Player-leave detection polls Factorio's connected-player count and reacts only to a confirmed positive-to-zero transition rather than a single disconnect log line.

## Release verification baseline

Before publishing a release, run:

```sh
npm ci
npm test
npm run build
cd src
go version # must report the patch version required by go.mod
go test ./... -short -count=1
go vet ./...
go run honnef.co/go/tools/cmd/staticcheck@v0.8.2 ./...
go run golang.org/x/vuln/cmd/govulncheck@v1.7.0 ./...
cd ..
python3 scripts/validate-unraid-template.py
python3 scripts/validate-source-layout.py
```

CI additionally runs Python repository validators, targeted Go race tests, the synthetic browser matrix, mounted-directory transaction tests, a production image build and the required-persistence/split-mount entrypoint checks. Its separate disposable real-engine matrix creates tiny worlds, exercises live RCON/checkpoints and verifies restart/recreation with combined and split persistence. It does not use a Mod Portal account or a private save. `scripts/smoke-new-world.sh` remains a separate opt-in manual check for a disposable installation. See [CONTRIBUTING.md](CONTRIBUTING.md) for both test paths, safety guards and prerequisites.

Validate generated release ZIP contents with `scripts/build-release.ps1` on Windows or `make gen_release` on Linux. Follow [RELEASE.md](RELEASE.md) only when a release is requested; an ordinary cleanup PR does not publish a version or container image.
