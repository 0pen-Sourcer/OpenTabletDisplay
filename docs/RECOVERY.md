# Recovery and upgrade guide — OpenTabletDisplay / FSDL

If an older version fails during installation, repeatedly opens PowerShell windows, leaves Sunshine notifications running, or creates an unwanted second display, **do not wipe all of your Windows or Android drivers**. Versions 3.1.x and 3.4 have different uninstall paths.

## 1. Stop the old agent

Disconnect the Android USB cable, close the app and check **Task Manager → Details** for **FSDL-Agent.exe**. If it is responsible for the recurring PowerShell windows, end that exact process.

Open **Task Scheduler → Task Scheduler Library** and, if present, disable only these tasks while troubleshooting:

- `FSDL USB Display Agent`
- `FSDL USB Bridge Agent`

Do not disable other system tasks. If neither task is present, skip this step.

## 2. Preserve useful information

If present, back up `%LOCALAPPDATA%\FSDL\logs`. Keep any needed device-enrollment records, and back up your Sunshine configuration and pairing details if Sunshine serves other Moonlight clients. Do not post private tokens, IP addresses, device serial numbers or passwords in public bug reports.

A failed installation may have installed only some dependencies. Check the actual system state before assuming they all exist.

## 3. Remove the app, not unrelated drivers

- **3.4 RC4:** Open **Preferences & help → Choose components…**. OpenTabletDisplay/USB integration is required; optional Sunshine or virtual-display removal is available only when the app can prove ownership of the installed component. A disabled checkbox does not prove the component is absent.
- **3.1.x:** Use Windows Installed apps or the original version's documented uninstall path, if accessible. If an old unsigned PowerShell script is blocked, **do not bypass the Windows execution policy** to execute it. You can stop the specific agent process and task first and use Windows-native removal for any separately installed dependencies.

If no uninstaller works, verify the exact identity of the FSDL scheduled task and app-owned `%LOCALAPPDATA%\FSDL` directory before removing them. Do not blindly delete or recurse into an unknown folder. Restart Windows after removal.

## 4. Sunshine may remain installed

OpenTabletDisplay does not always own Sunshine, and other Moonlight devices may depend on it. **Keep Sunshine if you use it for other purposes.** If you no longer need it, uninstall **Sunshine** from Windows Settings → Apps → Installed apps. Do not manually delete its Program Files folder while its service is registered.

If Sunshine notifications persist after app removal, check Sunshine itself before assuming the USB agent is still installed.

## 5. Remove a virtual display only after identifying it

If an unwanted second display remains, inspect **Device Manager → Display adapters**. OpenTabletDisplay uses MttVDD (MikeTheTech), ordinarily with hardware ID `ROOT\MttVDD`, which may enumerate under a `ROOT\DISPLAY` instance. Identify the device before selecting **Uninstall device**.

Uninstalling a device does not necessarily remove its stored driver package. If full driver-store cleanup is required, use an elevated terminal to inspect `pnputil /enum-drivers`, find the entry with **Original Name** `mttvdd.inf`, and verify its **Published Name** on that PC. Only then use `pnputil /delete-driver <verified-oemNN.inf> /uninstall` if the package is unused and its removal is appropriate. Windows may refuse an in-use package; don't add `/force` as a workaround.

**Never guess an OEM INF number**, and never remove NVIDIA, AMD or other unrelated physical-display drivers. A stored MttVDD package alone does not prove an active extra monitor or fault.

## 6. Check cleanup before trying a newer build

After restarting, verify that repeating PowerShell windows have stopped, unwanted FSDL startup tasks are absent, and Windows Display settings show the intended monitors.

Get the newer Windows ZIP and its checksum from [GitHub Releases](https://github.com/0pen-Sourcer/OpenTabletDisplay/releases/latest), verify and extract the complete archive, and follow the native app's setup flow. The new executable is unsigned; **do not disable Defender, Smart App Control, antivirus or driver-signature verification** to run it. A block or quarantine should be reported with the exact product verdict.

For support, open an [issue](https://github.com/0pen-Sourcer/OpenTabletDisplay/issues) with Windows version, installed app version, Android model, exact error and sanitized diagnostics. The RC4 automated tests passed, but USB/GPU/driver behavior and selective uninstall across physical devices are not universally validated.
