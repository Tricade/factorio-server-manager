## Highlights

- Factorio Server Control 0.21.3 fixes two security issues in the tools that build the web interface and refreshes the Ubuntu runtime image.
- No migration is required. Updating the manager does not switch your active profile, mods, game mode or Factorio release.

## Added

- The dependency tests now check every locked copy of js-yaml and enforce the updated security minimum for postcss-selector-parser, including nested copies.

## Changed

- Update Axios, React Router, React Hook Form and Go's x/crypto library.
- Refresh the Node 24 and Go 1.26.12 build images, Webpack, Babel, cssnano and Playwright. The mounted-directory tests now use the same Go image as the production build.

## Fixed

- Prevent excessive CPU and memory use when the UI build reads certain YAML configurations or parses complex CSS selectors.

## Security and privacy

- The fixes are [js-yaml 4.3.3](https://github.com/advisories/GHSA-2xrw-5p2q-h55j) and [postcss-selector-parser 7.2.1](https://github.com/advisories/GHSA-67xj-gfww-g738). Both are build dependencies. The running manager does not use them to process saves, mods or configuration uploads.
- No new network destinations, credentials or telemetry are required.

## Compatibility and migration

The API, environment variables, ports and data formats are unchanged. Keep `/opt/fsm-data` and **either** one `/opt/factorio` mount **or** the three split mounts for saves, mods and config. Do not mix the layouts.

## Upgrade and rollback

1. Save and stop the game cleanly. Back up the manager data and the entire configured Factorio data layout together.
2. Pull `ghcr.io/tricade/factorio-server-manager:0.21.3` and recreate the container with your existing mounts and 180-second stop timeout. For a native installation, stop the manager and replace the executable and UI together, keeping your configuration and data.
3. Restart the manager. Check the version in the sidebar, the active profile and the selected game version. Your existing autostart setting still applies.

To roll back, stop the game and manager, switch to the 0.21.2 image or matching archive, and restore the verified pre-upgrade backup if needed.

## Known limitations

- The container supports Linux amd64 and runs one Factorio server at a time.
- Split-mount installations need access to the official Factorio download service to restore the recorded game version after container recreation.

## Verification

- `factorio-server-manager-linux-0.21.3.zip`
- `factorio-server-manager-windows-0.21.3.zip`
- `SHA256SUMS`
- `ghcr.io/tricade/factorio-server-manager:0.21.3` (linux/amd64, SBOM and provenance)

Compare your archive's SHA-256 digest with its entry in `SHA256SUMS` before installing. The checks cover browser workflows, Linux and Windows builds, Go race and vulnerability scans, container persistence and representative base game and Space Age worlds.

Factorio Server Control is a maintained fork of the original Factorio Server Manager project and is not affiliated with or endorsed by Wube Software. Factorio is a trademark of Wube Software.
