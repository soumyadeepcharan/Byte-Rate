# Byte Rate

<p align="center">
  <img src="assets/ic_launcher.svg" width="120" height="120" alt="Byte Rate icon"/>
</p>

**Byte Rate** shows your internet speed in your phone's status bar, so you can see how fast your connection is without opening the app.

---

## What It Does

- Shows your **download** and **upload** speed, updated every second.
- Shows how much **mobile data** and **Wi-Fi data** you have used **today**.
- Lets you choose how speeds and data sizes are displayed.
- Starts again automatically after your phone restarts.
- Tells you when a new version is available and can install it for you.

---

## Features

### 1. Live speed in the status bar
- Shows **Down** (download) and **Up** (upload) speeds on one line.
- Shows today's **Data** (mobile) and **WiFi** usage on the same line.
- Each value has a small icon so you can tell them apart.
- The notification appears right away when monitoring starts.
- The small status-bar icon shows a live number: total speed, download only, or upload only. You choose.
- On Android 11 and older, the notification follows light or dark mode. On Android 12 and newer, it uses the standard system look.

### 2. Turn the indicator on or off
- Use the **Enable indicator** switch at the top of the Home screen.
- The first time you open the app, Android asks for notification permission. Byte Rate needs it to show the indicator.
- **Quit** (top bar) stops monitoring and removes the notification right away.
- To start again, turn **Enable indicator** back on.

### 3. Daily data usage
- Counts the mobile and Wi-Fi data you use **today**, starting at midnight.
- **Usage access** (optional, recommended) gives the most accurate totals, using Android's own usage statistics.
- Without it, Byte Rate estimates usage from the moment it started tracking that day. A number always appears.

### 4. Choose how numbers look
Go to **Settings → Display & units → Notification settings** to choose:
- **Speed units:** bytes per second (KB/s, MB/s) or bits per second (Kb/s, Mb/s).
- **Data usage units:** bits, decimal bytes (MB = 1000 kB), or binary bytes (MiB = 1024 KiB).
- **Speed shown in the icon:** total, download only, or upload only.

### 5. Start on boot and battery settings
- **Start on boot:** monitoring starts again after a restart, even if you quit or turned the indicator off before shutting down.
- **Disable battery optimizations:** asks Android to let Byte Rate run in the background. To undo it, switch the option off on the same screen.
- **Notification settings:** opens Android's notification settings for Byte Rate.

### 6. Update checks and in-app updates
- **When it checks:** when you open the app, when you're back online, after a restart or app update, and at most once a day.
- **Reminders:** when an update is found, you get a notification and a pop-up. You have **6 days** to update. Reminders appear up to three times a day: morning, midday, and evening.
- **Update Now:** downloads the update inside the app. You can **Pause**, **Resume**, or **Cancel** while it downloads, from the pop-up or the notification. The download continues if you leave the app.
- **Install Now:** opens the installer when the download finishes. The first time, Android may ask you to allow installs from Byte Rate. Allow it, then tap **Install Now** again.
- **Later:** closes the pop-up. You can still update any time within 6 days.
- **Installed from an app store?** **Update Now** opens that store's Byte Rate page instead.
- **Partial downloads:** an unfinished download can resume on the same day. After that, a fresh download starts.
- There is no "Check for updates" button. Checks run automatically.

**What if you don't update within 6 days?**
Byte Rate locks until you install the latest version:
- The update pop-up can no longer be dismissed.
- The speed indicator shows dashes (-) and a star icon instead of speeds.
- Your settings are kept. Install the latest version and everything returns to normal.

### 7. Navigating Settings
- **Back button:** on the Settings page, goes back to Home. On Home, it works as usual.
- **Top bar title:** shows "Byte Rate" on Home and "Settings" on the Settings page.
- **Larger header:** pull down from the top of Settings to open a larger header with the app name. Keep pulling to open it fully, or let go partway and it settles open or closed on its own.
- Pull back up to close the header.
- The header only opens when the Settings page is scrolled to the top.

### 8. Looks and feels native
- Built with Material Design 3, Google's current design system.
- On Android 12 and newer, colors can match your wallpaper (Material You).
- Choose **Light**, **Dark**, or **System default** in **Settings → General → Choose theme**.
- Screens use the full display edge to edge. Corners follow your phone's screen shape where supported.
- The layout adapts to phones and tablets, and follows your phone's rotation lock.

### 9. Help
- **Help & feedback:** suggest a feature or report a bug. It opens a pre-filled email that includes your device details.
- **About:** shows the version of Byte Rate you have installed.

---

## What You Need

- **Android 8.0 (Oreo) or newer.**
- An **internet connection** for update checks and downloads.

**Permissions**

| Permission | Needed? | Why |
|---|---|---|
| Notifications | Yes, for the indicator | Shows your speed in the status bar |
| Usage access | Optional, recommended | Gives the most accurate daily data totals |
| Battery optimization exemption | Optional | Keeps monitoring running in the background |
| Start on boot | Optional | Restarts monitoring after a reboot |
| Install unknown apps | Only for in-app updates | Lets Byte Rate install an update you downloaded inside the app |

---

## Getting Started

1. Turn on **Enable indicator** at the top of the Home screen.
2. Allow notifications when asked. Your speed appears in the status bar.
3. Set your units in **Settings → Display & units → Notification settings**.
4. Grant **Usage access** for the most accurate daily numbers.
5. Turn on **Start on boot** so monitoring resumes after a restart.
6. Tap **Disable battery optimizations** so Android doesn't pause Byte Rate.
7. Pick a theme in **Settings → General → Choose theme**.
8. When an update appears, tap **Update Now**, then **Install Now** when the download finishes.
9. To stop everything, tap **Quit** in the top bar.

---

## Troubleshooting

**The speed isn't showing**
- Make sure **Enable indicator** is on and notifications are allowed for Byte Rate.
- Dashes (-) with a star mean an update is overdue. Install the latest version.

**Daily data looks wrong**
- Grant **Usage access**. Without it, totals are estimates.

**The indicator stops after a while**
- Turn off battery optimization for Byte Rate and turn on **Start on boot**.
- Some phone makers add extra background limits. Check your phone's battery settings.

**The update pop-up keeps coming back**
- This is expected until you update. Tap **Update Now**, or install the latest version from your app store.

**Install Now doesn't install**
- Allow installs from Byte Rate when Android asks. You can also allow it in your phone's "Install unknown apps" settings, then try again.

**Long numbers are cut off**
- Values that are too long end with "…". Choose a shorter unit, such as MB/s instead of KB/s.

**The header won't open in Settings**
- Scroll the Settings page to the top first.

**I tapped Quit by accident**
- Turn **Enable indicator** back on at the top of the Home screen.

---

## Support

📧 **Email:** sdcgroupofficial@gmail.com

You can also use **Help & feedback** in the app. It fills in your device details for you.

---

## License

This project is provided as-is. See the LICENSE file for details.

---

Made with ❤️ in India by SDC Group