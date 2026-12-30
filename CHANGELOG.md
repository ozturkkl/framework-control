## 0.5.6 - 2026-12-30

- **NEW: deb and rpm packages** (#88): Each release ships `framework-control-service-x86_64.deb` and `.rpm`. They install the systemd unit and desktop entry and add a signed apt or dnf repository hosted on GitHub Pages, so updates arrive through `apt upgrade` / `dnf upgrade` (in-app updates are off for these installs). A beta repository is available too. See `LINUX_INSTALL.MD`.
- **NEW: Void Linux (runit) support** (#85): Install/uninstall scripts, Logs screen, and in-app updates now work on runit.
- **Windows shortcut icon fix**: Updates no longer remove the shortcut icon and other app files. Missing icons are restored on service start.
- **Snap `framework-tool` support** (#91): The service now finds the Snap package's `framework-tool` command.
- **Framework Desktop and battery-less devices** (#93): Power controls work again instead of failing with a 502, and settings always use the plugged in profile. Battery UI (Battery panel, power profile switcher, fan profile auto-switch) is hidden.
- **Power control explanations** (#92): Info tooltips on Energy Preference and CPU Governor explain how the two interact. EPP is no longer labeled AMD-only because it works with `intel_pstate` too.
- **Fan control lost after sleep/hibernation**: The EC returns to auto fan control on suspend, and the service never resent an unchanged duty. The service resends the current fan duty every 30 seconds, including on the first poll after a sleep of at least 30 seconds.
- **`framework_tool` download when GitHub rate limits** (#96): A fresh install now gets `framework_tool` even when the GitHub API limit for your network is used up, and the log says when that limit is hit.

## 0.5.5 - 2026-10-15

- **NEW: Dashboard layout customization** (#73): Drag panels around, make them full or half width, or hide the ones you don't need. Hiding a panel also disables the feature. Good for disabling sections of the app that don't play nicely with your workflow.
- **NEW: Fan profiles** (#74): Save fan setups (mode, manual duty, curve, per-fan overrides) as named profiles and switch from the profile menu in the Fan Control header. Profiles can also be assigned to plugged in and on battery to switch automatically when the power source changes.
- **NEW: Battery history graph** (#72): Background poll keeps up to 7 days of charge % and signed pack watts. `/api/battery/history` added. Window presets include 1 hour through 7 days and **Since last charge**. History sample interval is `battery.poll_ms` (5s–1min, default 15s).
- **Per-Fan calibration and improvements to the calibration process**: Per-fan duty-to-RPM mapping. One run commands all fans together, waits until each is stable, and stores a curve per fan (`fan.calibration.fans[]`). Live RPM overlay uses that fan's curve. The shared `points` field is removed - existing calibrations are treated as missing and need a re-run. Sampling waits for settle and a longer stable window so a slow fan response is not recorded as the next step. NOTE: Fan calibrations will have to be re-recorded.
- **Fan curve not responding after framework_tool 0.6.6** (#86): `framework_tool` 0.6.6 reports sensor names from EC firmware (e.g. `cpu_f75303@4d`) instead of the old fixed labels (`APU`, `F75303_CPU`), so saved curve sensors stopped matching and the fan curve stalled with an "undefined" temperature. The service now falls back to the hottest available sensor when none of the selected ones exist, and the UI resets the selection to all current sensors when it finds only stale names. Sensor dropdown is wider and truncates long names so temperature badges stay aligned.
- **Announcements**: A "What's new" modal. Can be turned off from the modal and reopened via "What's new" in Settings.
- **Config sync**: One UI config store plus SSE on config writes so open tabs stay in sync without polling.
- **Linux/AUR**: PKGBUILD makedepends are now `cargo`, `nodejs`, and `npm` (replacing `rust`) so AUR builds can compile the web UI and service.
- **Themes**: Curated set (Light, Dark, Extra Dark, Retro, Synthwave, Coffee, Terminal, plus System) with updated colors. Graphs sit on the panel background.
- **Other UI Fixes/Improvements**: Made some UI changes to improve coherence and the way everything sits/aligns. Minor improvements to graphs including bug fixes. Fixed a bug where Settings and Logs modals hide behind the header. Escape closes them. Better accessibility and tab control for modals. Narrow-screen overflow fixes for the header, power grid, battery panel, and sliders. Panel maximize animates cleanly. Added a Sponsor button in Settings linking to [GitHub Sponsors](https://github.com/sponsors/ozturkkl).

## 0.5.4 - 2026-07-03
- **framework_tool version selection** (#68): New Settings dropdown showing the active `framework_tool` version. Selecting a release tag is a one-off attempt to download, validate, and switch to that version.
- **Service**: Reduced background CLI process spawning and Windows WinRing0 driver churn (#66) - longer cache TTLs (RyzenAdj 15s, `framework_tool` power/charge-limit 5s), power reconcile loop slowed to 15s, telemetry default poll raised to 2s, and UI poll-interval minimums aligned with backend floors.
- **Linux**: AUR stable and beta packages; NixOS/nixpkgs install docs; `install-linux.sh --beta`. AUR marks `framework-system` at install time because of install capabilites.
- **Updates**: In-app self-updates hidden when `FRAMEWORK_CONTROL_UPDATE_REPO` is unset (e.g. AUR installs).

## 0.5.3 - 2026-06-14

- **Multi-fan control**: Per-fan manual/curve overrides for multi-fan laptops - shared global defaults with optional per-fan tabs, separate spin-down rate limits, and live per-fan RPM overlays on the curve editor. Backend fansetduty calls accept an optional fan index; config adds `fan.overrides[]` with per-index manual or curve settings that fall back to the global config when unset.
- **Fan curve**: Optional `rate_limit_down_pct_per_step` for slower spin-down than spin-up. `poll_ms` now lives on the global curve config (`GlobalCurveConfig`) rather than per-fan curve overrides, which share a single control-loop cadence.
- **Thermal API**: `/api/thermal` now returns `fans: [{ name, rpm }]` instead of a flat `rpms` array - fixes multi-fan ordering/naming on Framework 16 and treats stalled EC readings (65534 / "Stalled") as 0 RPM while preserving fan slot index.
- **Uninstall**: Windows MSI now removes runtime-created shortcuts, config, icons, logs, and auto-downloaded `framework_tool.exe` on uninstall without wiping them during in-app updates (`NOT UPGRADINGPRODUCTCODE` guard). Linux adds `uninstall-linux.sh` for one-command removal of the service, binary, config, desktop entry, and icon assets.
- **Service**: Removed the periodic `framework_tool --versions` liveness check that spawned a process every 5 seconds even when no UI was connected (#34). Tool health is now validated on demand - a failing call flags it and the background resolver confirms once with `--versions` before clearing it - and uses exponential backoff (5s up to a 5min cap) when the tool is missing instead of retrying installation every 5 seconds (#62).
- **Nix**: Removed the repo-root `flake.nix` redirect now that the package lives in nixpkgs (see 0.5.2).
- **Project**: Added `CONTRIBUTING.md` (outside contributions not accepted), a workflow to auto-close external PRs, and a streamlined PR template. Documented uninstall flows in `README.md` / `LINUX_INSTALL.MD` and expanded `service/.example.env`.
- **Dev**: Archive-peek temp dirs are always cleaned up after update checks; `build-msi.mjs` validates WiX Toolset (`candle.exe`) before building.

## 0.5.2 - 2026-07-15

- **Nix support**: Added `flake.nix`, `nix/package.nix`, and `nix/module.nix` for building and running as a NixOS service. Enables `services.framework-control.enable = true` in NixOS configurations. Work in progress toward a nixpkgs submission.
- **Removed bearer token auth**: Write endpoints no longer require a bearer token. Security relies on CORS + loopback-only binding (`127.0.0.1`), which covers the actual threat model. Simplifies setup across all platforms - no token configuration needed.

## 0.5.1 - 2026-02-28

- **Linux Power Management**: Native kernel interface support (AMD P-State EPP, cpufreq) replaces RyzenAdj on Linux. Exposes energy preference (EPP), governor selection, and frequency limit controls where available.
- **Power API**: `/api/power` response restructured with `power_control` object containing `capabilities` and `current_state`. Backend uses a unified interface across Windows (RyzenAdj) and Linux (native), with platform-specific power profiles in config.
- **Breaking Change**: `PowerResponse` API structure changed - clients must update to use `power_control` instead of flat `ryzenadj`/`ryzenadj_installed` fields.
- Power task refactored: extracted a generic drift-aware `Reconciler` utility (`service/src/utils/reconciler.rs`) that handles quiet-window, cooldown, and immediate-apply logic. Replaces inline TDP/thermal reapply state tracking.
- Backend modules (`ryzen_adj`, `ryzen_adj_parser`) are now conditionally compiled for Windows only; new `linux_power` module compiled for Linux only. `AppState` carries platform-specific power backend behind `#[cfg]` gates.
- RyzenAdj install/uninstall endpoints now return an "unsupported_platform" error on Linux instead of attempting Windows-only operations.
- UI: `UiSlider` replaced by `UiControlCard` component supporting both range sliders and select dropdowns (used for governor/EPP selection).
- UI: PowerControl panel is now fully capability-driven - controls appear based on `PowerCapabilities` reported by the backend rather than OS/CPU detection heuristics.
- UI: Frequency-limit mismatch warning shown when one power profile (AC or Battery) has frequency limits enabled but the other does not.
- Tooling: Added `.editorconfig`, `rustfmt.toml`, Prettier config (`.prettierrc.cjs`, `.prettierignore`); unified `lint` script runs ESLint + Prettier + `cargo fmt --check`; added `format` script.
- Service: Web server now starts immediately without waiting for `framework_tool` validation; CLI resolution/installation happens asynchronously in background, eliminating 60-second startup delay when tool is unavailable.
- Documentation: Removed hardcoded port references (8090) throughout documentation and scripts; install script now auto-detects the configured port from service logs and displays the actual URL.
- UI: Linux users now see a copy-able install command with one-click copy button instead of download link; manual install instructions and GitHub link provided as secondary actions.
- Linux: Added automated install script (`install-linux.sh`) that downloads latest release, installs binary to `/usr/local/bin`, sets up systemd service, and verifies installation with health check.
- Linux: Auto-update support with tar.gz extraction and in-place binary replacement (requires sudo/root permissions); service attempts automatic restart after update.
- UI: Update error messages now show specific backend error details (e.g., "installer asset not found") instead of generic text.
- Linux: Store config at `/etc/framework-control/config.json` instead of the Windows `ProgramData` path.
- Linux: Desktop entry support creates .desktop file in applications menu (~/.local/share/applications) using xdg-open. Detects actual user when service runs as root via SUDO_USER or active sessions.
- Linux: CI releases now build statically-linked binaries using musl target for compatibility with all Linux distributions; local builds remain dynamic for faster iteration.
- Build: Release artifacts now use stable naming (`framework-control-service-x86_64.msi` and `framework-control-service-x86_64.tar.gz`) for easier update system parsing.
- Build: Windows workflow now uses single runner calling `build-msi.mjs` for all steps (build web, build service, create MSI), reducing build time from ~8min to ~3min by avoiding redundant compilation across separate steps.
- Refactor: Renamed `zip_extract.rs` to `extract.rs` and added tar.gz extraction support; `download_to_path` now automatically extracts both zip and tar.gz archives using system tools.
- Removed macOS-specific code since Framework laptops don't support macOS (update system, UI icons, CLI helpers, comments).

## 0.5.0-beta.2 - 2026-02-01

- Service: Web server now starts immediately without waiting for `framework_tool` validation; CLI resolution/installation happens asynchronously in background, eliminating 60-second startup delay when tool is unavailable.
- Documentation: Removed hardcoded port references (8090) throughout documentation and scripts; install script now auto-detects the configured port from service logs and displays the actual URL.
- UI: Linux users now see a copy-able install command with one-click copy button instead of download link; manual install instructions and GitHub link provided as secondary actions.
- Linux: Added automated install script (`install-linux.sh`) that downloads latest release, installs binary to `/usr/local/bin`, sets up systemd service, and verifies installation with health check.
- Linux: Auto-update support with tar.gz extraction and in-place binary replacement (requires sudo/root permissions); service attempts automatic restart after update.
- UI: Update error messages now show specific backend error details (e.g., "installer asset not found") instead of generic text.
- Linux: Store config at `/etc/framework-control/config.json` instead of the Windows `ProgramData` path.
- Linux: Desktop entry support creates .desktop file in applications menu (~/.local/share/applications) using xdg-open. Detects actual user when service runs as root via SUDO_USER or active sessions.
- Linux: CI releases now build statically-linked binaries using musl target for compatibility with all Linux distributions; local builds remain dynamic for faster iteration.
- Build: Release artifacts now use stable naming (`framework-control-service-x86_64.msi` and `framework-control-service-x86_64.tar.gz`) for easier update system parsing.
- Build: Windows workflow now uses single runner calling `build-msi.mjs` for all steps (build web, build service, create MSI), reducing build time from ~8min to ~3min by avoiding redundant compilation across separate steps.
- Refactor: Renamed `zip_extract.rs` to `extract.rs` and added tar.gz extraction support; `download_to_path` now automatically extracts both zip and tar.gz archives using system tools.
- Removed macOS-specific code since Framework laptops don't support macOS (update system, UI icons, CLI helpers, comments).

## 0.4.3 - 2025-11-27

- Battery: Disabling max charge limit now performs a no-op instead of forcing 100%, allowing users to rely on their BIOS/EC charge limit configuration. Charge-rate (C) control now supports 0.05 as a minimum value to avoid users getting stuck at 0.
- Power: Fixed the max TDP unlock state not persisting after refresh; the UI now restores the correct unlock state when reloaded.

## 0.4.2 - 2025-11-24

- Battery: New Battery panel with live stats (health, C-rate, ETA) and configurable max charge limit / charge-rate (C) with SoC threshold; background task applies settings at boot.
- Power: `/api/power` now returns richer battery telemetry plus charge-limit info and is used by the power task to pick AC/Battery profiles based on AC presence.
- UI/Theme: In-app theme selector using DaisyUI themes (persisted via config and local storage) with early apply, plus updated device header imaging and more predictable tooltips.
- Sliders: Power/Battery sliders now support safe vs extended ranges, allow optional cap overrun, and display higher-precision values where useful.
- Tooltips: Unified global dismiss logic (outside click / Escape) and fixed a few cases where tooltips were either too sticky or closed unexpectedly.
- Fixed temp limit not applying on initial boot in some cases.
- Misc: Small power/battery header polish (better charger wattage display, ETA wording) and minor fan-curve interpolation/test tweaks. UI improvements, fixes.

## 0.4.1 - 2025-11-10

- Sensors: New panel with live graphs and history; moved current TDP and thermal limit to the Power panel.
- Telemetry: Background sampling with configurable poll/retention and a new history API (`/api/thermal/history`).
- Tooltips: Replaced DaisyUI tooltips with a lightweight portal-based action; fixes clipping and stray scrollbars.
- Fan Control: Header mode selector overlay, compact point tooltip + keyboard control, and reliable reapply after tool reconnects.
- Layout/UI: Switched to flex-wrap layout; unified panel/header spacing; standardized chart padding; removed header/flip animations; introduced `web/src/components/GraphPanel.svelte`.
- MultiSelect: Unique input IDs; dropdown auto-aligns left/right; no invisible overlay after closing.
- Windows installer: Prevented desktop/start shortcuts from reappearing on auto-update.
- Misc: Minor spacing tweaks in `Panel` and `UiSlider`.

## 0.4.0 - 2025-10-12

### Backend: Power management, CLI, and reliability

- Add AC/Battery power profiles with per-setting enabled flags; task auto-selects by AC presence and applies only enabled values.
- Implement conservative TDP reapply (quiet window + cooldown, tolerance) using `ryzenadj --info` for improved stability.
- Add minimal 2s TTL cache to reduce repeated CLI calls; clear cache and propagate errors on failures.
- Refactor CLI wrappers under `service/src/cli/` (e.g., `framework_tool.rs`, `ryzen_adj.rs`) for future tool integrations.

### Frontend Web UI: Telemetry, power controls, shortcuts

- Add `Telemetry.svelte`: compact live card showing TDP (W), Thermal (°C), Battery % + charging state via `/api/power`.
- Power panel: AC/Battery tabs, per-setting Enabled flags, AMD-only gating on Intel (via `/api/system`), battery-range hinting.
- Shortcut install: streamlined flow assumes success if API returns; UI reflects created state.

### Shared utilities and developer experience

- Introduce `service/src/utils/` modules: `github`, `wget`, `download`, `zip_extract`, `fs`, `global_cache`.
- Typed, parsed responses across routes to align with generated OpenAPI models.

### Installation and packaging

- Validate `framework_tool` after WinGet; fall back to direct download if resolution fails or tool is missing.
- On-demand RyzenAdj install endpoint with clear errors if installation is blocked (e.g., AV).
- MSI build/docs updated for new env variables and features.

### Breaking changes

- `/api/power`, `/api/thermal`, and `/api/versions` now return parsed, typed JSON objects.
- Frontend policy: always use the generated OpenAPI client (`DefaultService`, `OpenAPI`); do not use `fetch` directly.

### Documentation and versioning

- Update `PROJECT_SUMMARY.md` and `README.md` for new endpoints, UI components, CLI wrappers, and OpenAPI usage.
- Bump service version to `0.4.0`; update dependencies as needed.

### Other improvements

- Fan curve: standardize on `sensors: string[]`. The service uses the max temperature across selected sensors. Frontend shows dynamic sensor list (from `/api/thermal`) and always saves an array (single selection uses a one-element array).
- Windows shortcuts: Brave app-mode support with `.url` fallback; improved detection/status.
- Improved detection and state reporting for missing `framework_tool`.
- Miscellaneous fixes and UI polish.

## 0.3.3 - 2025-09-01

- PWA offline support with passive caching
- Auto-update service (6h checks) + MSI install flow (Windows)
- Windows shortcuts: Start Menu + Desktop
- Embedded static UI in backend; global CORS
- New Settings modal: check/apply updates, auto-install toggle, pause
- Shortcut installer UI
- MSI build + icon generation pipeline
- New env vars: port, update repo, API base, token
- Dependency updates (rust-embed, poem, reqwest, vite-plugin-pwa, etc.)

## 0.1.0 - 2025-09-01

- Initial tracked changelog. Use Unreleased above for next changes.
