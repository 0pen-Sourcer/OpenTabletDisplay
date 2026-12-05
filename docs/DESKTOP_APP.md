# OpenTabletDisplay 3.4 native setup preview

OpenTabletDisplay's everyday desktop interface is now a **compiled, self-contained .NET 10 WPF executable**. It is not a PowerShell-hosted window. Users need no separate .NET installation. The app starts as a normal Windows user; the installer and uninstaller request Windows administrator approval. Sunshine service controls try existing Windows permissions first and request UAC only when Windows requires it.

## First launch

1. Download the full, checksum-verified Windows release archive, not GitHub's auto-generated source ZIP. Extract it completely.
2. Open **OpenTabletDisplay.exe**. The overview identifies Sunshine and the virtual-display driver using native Windows APIs.
3. Choose **Set up & connect → Install / repair**. Accept Windows UAC if you authorize installation of pinned verified dependencies. Antivirus verdicts stay in force. Do not disable endpoint protection to make setup succeed.
4. While installing, the UI displays the actual installation log and alerts when no progress is logged. Driver and USB controls remain unavailable until the one-time setup commits.
5. Connect your Android device using a real USB data cable, unlock it, enable USB debugging, and approve the Windows computer's RSA prompt.
6. Select **My devices → Scan connected Android devices**. Choose an authorized device to enroll; no automatic enrollment of unknown or additional devices.
7. Install the official Moonlight app on Android, pair with Sunshine through its local web UI, then open Desktop. A one-time gnirehtet VPN connection prompt may appear; ordinary Android USB tethering must remain OFF.

After setup, normal use should be cable → Android authorization (if necessary) → Moonlight Desktop. It is not necessary to keep OpenTabletDisplay's control window open. A dedicated no-console Go agent runs as a limited-user scheduled task at login; there is no background PowerShell desktop or watchdog.

## Native Windows controls

- **Overview:** installed-vs-connect state, **Start/Stop Sunshine** controls, Sunshine service state **and separate local endpoint health**, exact ROOT\MttVDD hardware ID, Android enrollment, and host address.
- **Set up & connect:** one-time Windows setup; after installation, guide Android authorization and Moonlight onboarding instead of showing an install CTA. USB operations display elapsed time without inventing progress percentages.
- **My devices:** asynchronous, bounded USB device scans, explicit serial validation and enrollment; one USB action at a time.
- **Diagnostics:** bounded local log reads and connection doctor, never automatically uploaded, opt-in sanitized export.
- **Preferences & help:** separate Start/Stop Sunshine controls; choose **Start automatically** (with Windows) or **Start manually** (only when requested); trusted support links, diagnostics and guarded uninstall.
- **Audio:** Android Moonlight → Settings → Host Settings → **Play audio on PC** enables host speaker playback, but also streams audio to Android. For PC-only listening, mute Android's media volume. The desktop app does not silently rewrite Windows default audio output.

Stopping Sunshine disconnects any active Moonlight stream but does not uninstall the display driver, clear Moonlight pairing, or erase Android enrollment. Selecting Manual startup does not stop an already-running stream. The app is single-instance and does not start the USB transport merely because its executable is double-clicked. The separate FSDL runtime is not intended for direct use by consumers. A bare FSDL.exe invocation displays help only.

## Security commitments

- No AVG/Defender disabling, antivirus exclusions, quarantine restores, security bypass, silent Android RSA trust, or silent VPN permissions.
- The user-facing GUI **and administrator-approved setup/uninstall path** are implemented in compiled .NET 10 code. The packaged Windows ZIP contains no PowerShell or batch installer scripts. Native setup verifies pinned hashes, requires Windows-trusted upstream signatures, and refuses account-identity mismatches. Windows PowerShell execution policy is neither inspected nor altered during setup.
- Exact pinned download SHA-256 checks and valid upstream signatures where supplied; local package manifest verifies extraction integrity.
- Main app runs unelevated; UAC is user-triggered. Sunshine Start/Stop and Manual/Automatic actions are restricted to the exact `SunshineService` service and refuse different-account elevation. Startup settings do not stop or start Sunshine implicitly. Commands use fixed native APIs and .NET argument lists, not arbitrary shell strings.
- No remote telemetry, personal data uploads or cloud login. Logs can contain local device information; exported reports have basic redaction but must still be reviewed.
- **Unsigned apps may legitimately be quarantined for review.** Passing CI or hash checks does NOT override a security product's verdict and does NOT establish trusted publisher identity.
- Code signing and independent security verification are required before publicly promoting a stable release.

## Current limitations

- This app targets Windows 10/11 x64 and Android Moonlight/ADB. It does not support iOS, Linux/macOS host, or every Android ROM.
- First setup requires network access for pinned Sunshine, VDD/NefCon (if VDD absent), Android Platform Tools, and gnirehtet. The native installer checks the USB transport helper before changing Sunshine or the display driver.
- Real Moonlight video, touch, protected-content behavior, GPU encoders, multi-monitor layout, USB reconnect, hibernation and driver rollback **must be validated on physical hardware**, not inferred from CI.
- Standard Windows accounts requiring different administrator credentials can have per-user setup ownership issues. That multi-user elevation path is NOT certified until tested.
- The application's own publisher certificate is not yet configured. Do not tell users to weaken Windows security.

## Support workflow

Open **Diagnostics**, inspect the latest installation and USB preparation error, and check AVG/Defender protection history for the exact affected executable. Determine whether the event was a scan, a quarantine, a suspicious-behavior detection, or a final malware verdict before attempting any retry. A blocked executable should not be force-run.

## Remove OpenTabletDisplay vs remove Sunshine

Clicking **Preferences & help → Choose components…** opens a native selection dialog instead of immediately uninstalling. The Windows Installed apps entry opens the same uninstall section.

- **OpenTabletDisplay & USB integration (checked, required):** Remove the desktop app, reconnect agent, owned local files and restore only app-changed Sunshine settings.
- **Sunshine (unchecked, optional):** The checkbox becomes available only if the installation record claims ownership AND Windows Installer confirms a single matching pinned-version Sunshine MSI. Removal invokes the MSI by its exact verified product GUID, not a registry-supplied arbitrary command. It disconnects Moonlight streams and may require a restart.
- **Virtual display device (unchecked, optional):** Available only when installation records identify specific VDD device instance IDs that Windows still reports with the expected driver hardware ID. Only those exact devices are removed. The shared Windows driver package may remain.
- **Unknown or previously installed dependencies:** Their checkboxes are disabled with an explanation. Users can manage them independently in Windows Settings; this app will not guess ownership.
- A **second confirmation** lists exactly what will be removed and kept before an administrator-approved native operation. No downloaded ZIPs are removed from Downloads.

Uninstalling OpenTabletDisplay alone does **not** stop or remove Sunshine. It may continue sending notifications until the user stops it or explicitly opts into eligible removal. Because Sunshine and display drivers can also serve other programs, their removal is never automatic. This selector is a test candidate and still needs on-device validation.

## Stable release gate

1. Windows CI builds a self-contained WPF EXE, runs its offline window/serial/redaction smoke test and Sunshine-action account-identity guards, checks exact package files and embedded icon, and verifies SHA-256.
2. Real Windows 10/11 install and uninstall (including existing Sunshine) without settings loss, standard-user account tests, accessibility and scaling checks.
3. Real Android USB authorization, gnirehtet/VPN permission, Moonlight stream, touch, resolution, sleep/reconnect and multiple-device tests.
4. Trusted code signing for OpenTabletDisplay.exe, FSDL.exe AND FSDL-Agent.exe, plus documented source/build provenance and security review.

The 3.4 RC4 Windows ZIP is publicly available, but its executables are unsigned and automated CI alone does not prove real-device compatibility. Published release status does not imply hardware certification.
