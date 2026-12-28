# Nour Slider user guide

[Project home](README.md) · [الدليل العربي](GUIDE.ar.md) · **v3.4.1**

## Install or upgrade

Use an external monitor with DDC/CI brightness support. Enable DDC/CI in its hardware menu. Windows 10 is the target platform. Windows 11 may work but has not been tested. Try the in-app slider first.

- **Portable** is ready to run. Extract the archive if needed and run Portable from a writable local folder. One edition is enough.
- **Setup** offers language, location, shortcut and startup choices. The initial language is English. To upgrade from 3.2, exit the running copy and run Setup. The installer uses your existing registered location and preferences. Select your preferred language during setup.
- **Local 3.3 testers** should turn off Start with Windows in Nour Slider Test and exit it before launching the stable app. The separate test copy has independent preferences and can compete for the same shortcuts.

| Choose a language | Select installation options |
| --- | --- |
| ![Language selection](images/en-language.png) | ![Folder and shortcut options](images/en-setup.png) |

The default installation folder is `%LOCALAPPDATA%\Programs\Nour Slider`. If you move a portable copy, enable startup again from its new location.

## Control one display or several

1. Click the sun icon in the notification area to open Settings. You may need to expand the hidden icons. Use **العربية** to switch languages.
2. Select your monitor under **Controls**. The model and current brightness appear here. Drag the horizontal slider or click the percentage to type a whole number from **1 to 100**. Press **Enter** to apply or **Esc** to cancel. Fractions and values outside the range are rejected. Launching the application again opens the existing settings window. Click **Refresh** after reconnecting a display.
3. For multi-monitor brightness control, enable **Sync brightness across supported displays**. Your next adjustment sends the same percentage to each compatible monitor. Identical percentages can look different across models.
4. Click **Done** to keep the app running in the tray. Open Action Center with **Win + A**. Click the sun above the bar to reopen Settings.

![Controls with a display selected and synchronization enabled](images/en-controls.png)

| Action | Control |
| --- | --- |
| Set a specific level | Drag the slider or click the track |
| Adjust one step | Click **+** or **−** |
| Brightness keyboard shortcuts | **Ctrl + Alt + ↑** or **Ctrl + Alt + ↓** |
| Mouse wheel brightness control | Roll the wheel over the sun icon in the tray |
| Quit | Right-click the sun and choose **Exit** |

The initial step is 5 percentage points. Choose 1–20 in Settings. You can turn the shortcuts and tray wheel control on or off separately.

## Adjust brightness from the tray

Hover over the **Nour Slider** icon by the clock to see the selected monitor and its brightness. Leave the pointer there and scroll up to brighten or down to dim. The percentage changes in the open tooltip without opening Settings or moving the pointer away. Sync applies these changes to all supported displays.

![Live tooltip after scrolling to 45%](images/en-tip.png)

In **Controls**, toggle **Scroll on the tray icon to adjust brightness**. Turning it off leaves the tooltip available.

## Customize the shortcuts

Select **Customize** next to **Brightness keys**. Select Increase, press the new combination, then do the same for Decrease. Use Ctrl or Alt with a letter, number, arrow or F1–F11. Shift is optional. Click **Save** to apply both shortcuts. Use **Reset defaults**, then **Save**, to restore the original pair.

![Customize the increase and decrease shortcuts](images/en-keys.png)

Nour Slider warns about duplicates and common Windows shortcuts. It checks whether Windows can register both combinations on save. Windows may intercept some shortcuts before the editor sees them. App-specific shortcuts cannot all be detected.

## Resize, minimize or exit

Resize or maximize Settings. The Controls page uses two columns when space permits and scrolls vertically when needed. The saved position and size are fitted to the available work area on reopening.

![Wide settings window](images/en-wide.png)

- **Done** hides Settings while the app continues running.
- **Exit app** and the window close button offer **Exit**, **Minimize to system tray** and **Cancel**.
- Right-click the tray icon for **About** or choose **Exit** to quit immediately without a confirmation.

![Exit, minimize or cancel](images/en-exit.png)

## Choose the appearance

Under **Controls → Theme**, choose **System**, **Dark** or **Light**. System follows the Windows app color setting. Your choice is saved locally. The Nour mark appears in Settings and on the brightness bar.

![Nour Slider in light mode](images/en-light.png)

## Schedule brightness by time of day

In **Schedule**, enable the daily schedule, enter a local time and percentage, then click **Add / update**. Entering the same time replaces its level. Select an entry and choose **Remove** to cancel it. The example below sets 70% at 08:00, 48% at 17:00 and 22% at 22:00. No schedule is enabled by default.

![Daily brightness schedule with three example times](images/en-schedule.png)

The automatic brightness scheduler runs while Nour Slider is open, including in the tray. After sleep it applies the latest missed entry. Scheduled changes follow the selected display and sync setting. If you exit the app, changes due while it is closed are skipped.

<a id="updates"></a>

## Updates and recovery

Select **Updates → Check for updates**. When a stable GitHub release is available, review its version, download size and notes. Choose **Update now**, **Remind me later** or **Skip version**. A manual check will still show a skipped release.

![Stable update preferences](images/en-updates.png)

Optional automatic checks run every 1, 7 or 30 days while the app is running. Update checks use HTTPS. GitHub receives the application name and version in the request and can see the connection IP address. Nour Slider sends no preferences or display logs.

Before closing the app, the helper verifies the update manifest using the embedded public key and compares SHA-256 file digests. It keeps a `.bak` beside each replaced file and attempts to restore the previous version if the replacement or launch fails. The portable filename stays the same to keep shortcuts working. Check the version inside Settings after restart.

To check a manual download, run this command in PowerShell in the download folder. Adjust the filename if necessary. Compare the result with the matching line in [SHA256SUMS.txt](https://github.com/mohammad-alasfar/Nour-Slider/releases/download/v3.4.1/SHA256SUMS.txt). If they differ, do not run the file. A checksum alone cannot verify the publisher.

```powershell
Get-FileHash -LiteralPath ".\Nour-Slider-v3.4.1-Setup.exe" -Algorithm SHA256
```

## Troubleshooting

- **Missing brightness slider in Windows 10?** Open the full Action Center with **Win + A**. Leave space beside the panel. If the panel fills the screen, use the tray or keyboard.
- **An exclamation mark appears on the bar.** Check DDC/CI in your monitor's own menu. Try connecting directly without a dock, then refresh and select the display again.
- **Shortcuts unavailable?** Another utility may have reserved them. Resolve the conflict and re-enable **Brightness keys**.
- **Update check failed?** Check access to GitHub and write permissions in the app folder. If recovery fails, keep the backup and get a fresh copy from [Releases](https://github.com/mohammad-alasfar/Nour-Slider/releases).

## Uninstall

Open **Uninstall.exe** in the installation folder or select **Nour Slider** in Apps & features. Close any open update prompt. After you confirm, the uninstaller requests a graceful exit from the installed application and closes automatically on completion. Leave **Keep my settings** checked for a future installation. Clear it and confirm to remove the preferences and schedule shared with the portable copy. Either choice removes the technical log. Cancel leaves the installation intact. Portable users can turn off startup and exit without an uninstaller.

![Choose whether to retain settings when uninstalling](images/en-uninstall.png)

## Privacy and contact

Nour Slider does not send telemetry or analytics. It checks the Windows panel's position and visibility without reading notification content. The tray wheel listener is active only while hovering over the icon. The application stores these local files in `%LOCALAPPDATA%\Nour Slider`.

- Check data includes the last check time, skipped version if any, and a helper executable that runs on demand.
- `settings.ini` contains preferences, shortcut keys, window position and size, the selected display slot and daily schedule.
- `technical.log` contains only the app version, Windows version and architecture, system UI language and display models. A refresh replaces the previous snapshot.

The Windows startup option uses the current user's Run entry. External links open only when clicked. **About** lists Eng. Mohammad AlAsfar's [LinkedIn](https://www.linkedin.com/in/mohammad-alasfar/), [GitHub](https://github.com/mohammad-alasfar), [Facebook](https://www.facebook.com/Eng.Mohammad.Alasfar/), [Telegram](https://t.me/Eng_Mohammad_Alasfar) and [Instagram](https://www.instagram.com/eng.mohammad.alasfar/). The WhatsApp button opens a draft in the selected language. You decide whether to send it.

![Developer and contact links](images/en-about.png)

## License

Use the distributed application free of charge at home or at work. The source remains private. See the [terms of use](LICENSE.txt).

© 2027 Eng. Mohammad AlAsfar  
All Rights Reserved.  
Free for personal and commercial use.  
Source code is proprietary.
