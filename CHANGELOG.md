# Changelog

## 3.4.0-rc.4 — Native Windows setup and recovery fixes (2026-11-26)

- Published Windows x64 ZIP with native WPF installer and service/device management UI; no user-facing PowerShell setup scripts in the ZIP.
- Added contextual Sunshine service controls, USB enrollment and diagnostics, display onboarding and a component-aware uninstall dialog.
- Fixed recurring visible PowerShell windows created by FSDL-Agent during periodic Windows USB probes, with Windows regression testing.
- Verified Go cross-build, Windows packaging, native desktop self-test and release ZIP checksums in GitHub Actions.
- Historical v3.1.1 first-installation failures and upgrade cleanup are documented in [Recovery](docs/RECOVERY.md).
- RC4 is publicly available but the Windows executables are unsigned, and broad physical Windows/Android hardware acceptance remains outstanding.

## 3.2.0-rc.2 — Native Windows app and installation reliability (unreleased)

- Added a Windows desktop control center with first-run setup, live component health, Android connection guidance, diagnostic reports and safe device actions.
- Shipped a one-click GUI subsystem launcher, integrated installer, user Start Menu shortcut and local repair cache.
- Corrected virtual driver detection by matching the exact ROOT\\MttVDD hardware ID, including ROOT\\DISPLAY instances created by NefCon.
- Added Windows CI regression checks for clean installer logging, PnP identity and WPF interface loading.
- Release candidate: full USB hardware validation and publisher signing are still required before stable deployment.

## 3.1.1 — OpenTabletDisplay public release polish (2026-10-25)

- Public project name changed from **FSDL** to **OpenTabletDisplay** so the repository immediately communicates its purpose: use an Android tablet or phone as a real second Windows monitor over USB.
- README rewritten around the end-user problem, installation flow, USB-vs-video-input explanation, architecture, limitations, and hardware-validated status.
- Documentation now treats `FSDL` as the legacy/internal 3.x compatibility name rather than the product's public identity.
- Runtime executable, install path, scheduled-task name, state files, and Go module imports are intentionally **not** renamed in this docs-first pass; that migration requires an explicit compatibility/rollback plan.
- User-visible installer, status, uninstall, scheduled-task description, daemon banner, and Windows Apps display name now use **OpenTabletDisplay** while legacy internal identifiers remain stable.
- Release ZIPs now ship with a detached SHA-256 file in addition to the in-package checksum manifest.
- Added project badges, a roadmap, a device-testing guide/template, and clearer release/discovery surfaces.

## 3.1.0 — GitHub-ready wired Android display release

- Generalized FSDL from a single Lenovo test target to Android-over-ADB.
- Persistent hidden bridge agent; no `RUN_ME.cmd` console required for daily use.
- First healthy Android client is durably enrolled so other USB-debugging phones are not hijacked.
- USB bridge dependencies are downloaded/verified during install instead of on first daily cable connection.
- Reuses existing Sunshine/VDD installs or installs pinned dependencies on fresh systems.
- Selects the VDD using Sunshine's stable MTT display GUID rather than `DISPLAYn` mapping.
- Uses client-driven resolution and refresh rate instead of a hard-coded 1280×800 profile.
- Retires machine-specific bring-up knobs (NVENC adapter, 40 Mbps cap, forced 60 FPS floor, disabled controller) only when a strong legacy-FSDL profile match is detected.
- Makes the virtual display primary only during streaming and restores the desktop on disconnect.
- Real Android TCP + UDP self-tests before bridge READY.
- Improved ADB states: missing, unauthorized, offline, multiple devices.
- Opens official Moonlight/Play Store path instead of bundling/forking Moonlight.
- Transactional Sunshine config backup/restore on every install/upgrade and ownership-aware dependency removal.
- Uninstall restores only FSDL-owned Sunshine values and preserves settings the user changed afterward.
- Temporary VDD publisher trust only during install; no persistent publisher trust change.
- CI, release packaging, security policy, third-party notices, architecture and troubleshooting docs.

## 3.0.x — Hardware bring-up series

Internal bring-up builds established the VDD → Sunshine → ADB/gnirehtet → Moonlight architecture and fixed RNDIS routing, Sunshine listener startup, gnirehtet APK path, and Moonlight address-semantics failures.
