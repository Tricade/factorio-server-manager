## Highlights

- Factorio Server Control 0.21.2 is a security update for the manager. It includes fixes for HTTP processing and multipart uploads in [Go 1.26.12](https://go.dev/doc/devel/release#go1.26.12).
- No migration is required. The update does not install a different Factorio release or change the active profile.

## Added

- Regression checks now exercise CSS minification with Webpack's injected options and check nested build dependencies for known vulnerable versions.

## Changed

- Refresh the pinned Ubuntu 24.04 runtime image, Go crypto, system and text libraries, and frontend dependencies including Axios, React Router and React Hook Form.
- Update the Node build image, Webpack, Babel, PostCSS, Playwright and CI tooling. Node is not part of the production image.

## Fixed

- Prevent JavaScript-only options from reaching cssnano 10 and breaking production builds.
- Wait for save and player data in the viewer browser test so that navigating away does not interrupt the redirected dashboard's requests.
- Test file-lock retries against a controlled clock, keeping the actual file-lock behavior unchanged.

## Security and privacy

- The Go update addresses [media type allocations](https://pkg.go.dev/vuln/GO-2026-7037) and [multipart header retention](https://pkg.go.dev/vuln/GO-2026-7039). The existing upload limits are unchanged.
- The same update fixes [HTTPS proxy connection reuse](https://pkg.go.dev/vuln/GO-2026-7049), [IDNA processing](https://pkg.go.dev/vuln/GO-2026-7051) and [HTTP trailer handling](https://pkg.go.dev/vuln/GO-2026-7052). A scanner finding in a shared library does not mean every deployment uses the affected feature.
- Build-only fixes include [Node 24.24.0](https://nodejs.org/en/blog/release/v24.24.0/), cross-spawn 7.1.2 ([argument handling](https://github.com/advisories/GHSA-m6qr-m48x-3xhh) and [command handling](https://github.com/advisories/GHSA-w3gc-668g-rf8f)), [Terser 5.51.4](https://github.com/advisories/GHSA-6jpm-p5cq-9q44) and [semver 6.3.2](https://github.com/advisories/GHSA-rfgr-cjwv-66j6). Updating cssnano removes the affected [css-what](https://github.com/advisories/GHSA-4x64-245j-54h4) dependency.
- No new network destinations, credentials or telemetry are required.

## Compatibility and migration

- The API, environment variables, ports, users, profiles, saves, mods, checkpoints and configuration formats are unchanged.
- Keep `/opt/fsm-data` and **either** a combined `/opt/factorio` mount **or** all three split mounts for saves, mods and config. Do not mix the two layouts.

## Upgrade and rollback

1. Save and stop the game cleanly. Back up the manager data and the entire configured Factorio data layout together.
2. Pull `ghcr.io/tricade/factorio-server-manager:0.21.2` or `latest` and recreate the container with the same mounts and 180-second stop timeout. For native installations, stop the manager, replace the binary and UI files together, and retain your configuration and data.
3. Restart the manager and check the UI version, profile and game version. Your existing autostart setting controls whether the game starts.

For rollback, use the 0.21.1 image or matching archive and restore the verified pre-upgrade backup if needed. The older build lacks these security fixes.

## Known limitations

- The production container supports Linux amd64 and runs one Factorio server at a time.
- The automated game tests use representative base game and Space Age worlds, not every third-party mod or historical save.

## Verification

- `factorio-server-manager-linux-0.21.2.zip`
- `factorio-server-manager-windows-0.21.2.zip`
- `SHA256SUMS`
- `ghcr.io/tricade/factorio-server-manager:0.21.2` (linux/amd64, SBOM and provenance)

Compare the downloaded ZIP's SHA-256 digest with its entry in `SHA256SUMS`. The release checks cover Linux and Windows tests, browser navigation, Go race and vulnerability scans, container persistence, and game lifecycle tests for both storage layouts.

Factorio Server Control is a maintained fork of the original Factorio Server Manager project and is not affiliated with or endorsed by Wube Software. Factorio is a trademark of Wube Software.
