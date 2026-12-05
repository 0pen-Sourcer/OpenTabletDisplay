# Troubleshooting

Start with **OpenTabletDisplay → Diagnostics**. It reports setup logs, verified dependencies, the background agent, and Android connection issues. Log exports are local and optional.

## Android is invisible to FSDL

Check, in order:

- the cable supports data (MTP alone proves data capability, not ADB authorization);
- Developer options → USB debugging is ON;
- Android is unlocked;
- approve the PC's USB-debugging RSA prompt;
- Windows Device Manager does not show a failed ADB interface.

`FSDL.exe devices` distinguishes `device`, `unauthorized`, and `offline` states.

## Multiple Android devices are connected

FSDL deliberately refuses to guess before enrollment. Disconnect extra authorized devices, or run:

```text
FSDL.exe devices
FSDL.exe enroll SERIAL
```

## FSDL says USB tethering is ON

Turn off Android's normal USB tethering. FSDL uses ADB + gnirehtet instead and does not compete with RNDIS.

## Android shows the gnirehtet VPN request

Approve it. This is the local VPN interface gnirehtet uses to route the selected host address into the USB relay. It is expected on first setup and may reappear if Android clears/revokes the VPN permission.

## Moonlight says the PC is offline after it worked before

Use **Diagnostics** and confirm the FSDL agent is Ready/Running. The agent automatically rebuilds the bridge after cable reconnects and after a host IPv4 change. Pairing normally does not need to be repeated.

## Moonlight opens apps on the wrong monitor

Onboarding defaults to **Keep PC monitor primary** (`dd_configuration_option = ensure_active`), so the tablet stays an extended desktop. **Make tablet primary during streaming** is optional in Preferences. Sunshine may temporarily change the primary monitor if you select that option.

In Windows, open **System → Display**, click **Identify**, choose **Extend these displays**, arrange the monitors, and mark your physical screen as the primary display. **Win + Shift + Left/Right Arrow** moves the active window between monitors. Windows and applications can remember their last window location.

Also ensure **Use touchscreen as a trackpad** is OFF in Moonlight when you expect absolute/direct touch.

## PC speakers disappear or Steam Streaming Speakers becomes default

Enable Moonlight's **Play audio on PC** option if you want simultaneous host and Android audio. If Windows remains stuck on Steam Streaming Speakers after the stream ends, restart Sunshine and include Sunshine's audio log in a bug report.

## Installer cannot discover the virtual display

FSDL refuses to guess by `DISPLAYn`. Sunshine must enumerate exactly one virtual-display candidate. Re-running after Sunshine has restarted usually provides a fresh enumeration log.

The native installer selects the monitor using its verified hardware identity and the Sunshine display GUID, never an arbitrary Windows `DISPLAYn` index. If enumeration fails, use the app's Diagnostics and report the full error; no unsigned PowerShell repair script should be run.


## Recovering from older installers or recurring PowerShell windows

If the 3.1.0 / 3.1.1 installer failed, or the Windows desktop began flashing PowerShell windows, start with the [recovery and upgrade guide](RECOVERY.md). The Windows 3.1.1 installer has [documented first-run failures](https://github.com/0pen-Sourcer/OpenTabletDisplay/issues/11). Do not bypass antivirus or PowerShell execution-policy restrictions to run old installer scripts.

The recurring PowerShell-window bug in RC4's background FSDL-Agent was corrected in the November 26 build. If affected, stop the exact agent process and task, inspect what was actually installed, and replace the original binary with the newer package after checking the system.

## Uninstall and Sunshine notifications after removal

The published **3.4 RC4** app offers **Preferences & help → Choose components…**. OpenTabletDisplay/USB integration is selected; **Sunshine** and **Virtual display device** are optional and unchecked. Those optional choices are available **only** when the app's own installation state and Windows confirm they were created by OpenTabletDisplay.

When an optional component is preexisting or ownership cannot be verified, the checkbox is disabled and the component is retained. The wizard may remove an owned virtual-display **device** but **retains its driver-store package**. This is intentional, so shared components are not deleted.

If Sunshine continues running or showing notifications after OpenTabletDisplay removal, check whether it remains installed under **Windows Settings → Apps → Installed apps → Sunshine**. Uninstall Sunshine there only if other Moonlight clients/applications do not need it; do not delete its Program Files directory manually.

To remove a virtual display, first identify the exact **MttVDD** device and its ownership. Do **not** uninstall NVIDIA or AMD graphics drivers, and do not guess Windows `oemNN.inf` numbers. See [Recovery](RECOVERY.md) for precise steps.

For older **3.1.x** installers, the uninstall route differs; consult the recovery guide instead of relying on RC4's UI.
