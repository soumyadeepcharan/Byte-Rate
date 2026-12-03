# Byte Rate

<p align="center">
  <img src="assets/ic_launcher.svg" width="120" height="120" alt="Byte Rate icon"/>
</p>

**Byte Rate** is a lightweight Android app that shows your internet speed in your status bar. You don't need to open the app to see how fast your connection is. Your speed stays visible in a single line in your notifications.

---

## What You Can Do With Byte Rate

- See your **download** and **upload** speed, updated every second.
- See how much **mobile data** and **Wi-Fi data** you have used **today**.
- Choose how speeds and data sizes are shown (for example, MB/s or Mb/s).
- Start monitoring automatically after your phone restarts.
- Get notified when a new version of Byte Rate is available, and update from inside the app.

---

## Features

### 1. Live speed in the status bar

- Shows your current **Down** (download) and **Up** (upload) speed.
- Shows today's **Data** (mobile) and **WiFi** usage on the same line.
- Each value has a small icon in front of it, so you can tell them apart at a glance.
- Everything fits on one line in a notification that doesn't expand.
- The notification appears right away when monitoring starts.
- The notification color follows light or dark mode on Android 11 and older. On Android 12 and newer, it uses the standard system look.
- The small icon in the status bar shows a live number. You choose whether it shows total speed, download only, or upload only.

### 2. Turn the indicator on or off

- Use the **Enable indicator** switch at the top of the Home screen to start or stop the speed display.
- Android asks for notification permission the first time you open the app. Byte Rate needs it to show the indicator.
- The **Quit** button in the top bar stops monitoring and removes the notification straight away.
- To start again after quitting, turn the switch on again.

### 3. Daily data usage

- Counts the mobile and Wi-Fi data you use **today**, starting from midnight.
- **Usage access** (optional, but recommended): when you grant it, the totals come from Android's own usage statistics, which is the most accurate option.
- Without Usage access, Byte Rate estimates your usage from the point it started tracking that day. You still always see a number.

### 4. Choose how numbers look

Open **Settings → Display & units → Notification settings** to choose:

- **Speed units:** bytes per second (KB/s, MB/s) or bits per second (Kb/s, Mb/s).
- **Data usage units:** bits (Mb = 1000 Kb), bytes in decimal sizes (MB = 1000 kB), or bytes in binary sizes (MiB = 1024 KiB).
- **Speed shown in the icon:** total, download only, or upload only.

### 5. Start on boot and battery settings

- **Start on boot:** when your phone restarts, Byte Rate starts monitoring again. This works even if you quit the app or turned the indicator off before shutting down.
- **Disable battery optimizations:** one tap asks Android to let Byte Rate run in the background, so it isn't paused. To turn optimization back on, switch the option off. Byte Rate opens the same battery screen so you can restore it.
- **Notification settings:** opens Android's own notification settings for Byte Rate.

### 6. Automatic update checks and in-app updates

Byte Rate can tell you when a newer version is available.

- **When it checks:** when you open the app, when your phone gets back online, after your phone restarts or Byte Rate is updated, and at most once per day.
- **Reminders:** when an update is found, you get a notification and a pop-up. You have **6 days** to update. Reminders can appear up to three times a day, in the morning, at midday, and in the evening, at a random time within each window.
- **Update Now:** downloads the new version inside the app. You can **Pause**, **Resume**, or **Cancel** the download. The download keeps going in the notification even if you leave the app.
- **Install Now:** when the download is finished, tap this to install. The first time, Android may ask you to allow installs from Byte Rate. Allow it, then tap Install Now again.
- **Later:** closes the pop-up. You can update at any time during the 6 days.
- **Installed from an app store?** If you got Byte Rate from Google Play or another app store, **Update Now** opens that store's Byte Rate page instead.
- **Partial downloads:** an unfinished download can be resumed on the same day. After that, Byte Rate starts a fresh download.
- **There is no "Check for updates" button.** Checks run automatically.

**What happens if you don't update within 6 days?**
Byte Rate locks itself until you install the latest version:

- The update pop-up can no longer be dismissed.
- The speed indicator shows dashes (-) and a star icon instead of speeds.
- Your settings are kept. Once you install the latest version, everything returns to normal.

### 7. Settings that are easy to find

- Pull down from the top of the Settings page to open the larger header. The app name appears in the header, and the page dims slightly behind it.
- Keep pulling to open it fully, or let go partway and it settles open or closed on its own.
- Pull back up to close the header.
- The header only opens when the Settings page is scrolled to the top. Scroll normally the rest of the time.

### 8. Looks good and feels native

- Built with Material Design 3, Google's current design system. Buttons change shape smoothly when pressed.
- On Android 12 and newer, colors can match your wallpaper (Material You).
- Choose **Light**, **Dark**, or **System default** in Settings → General → Choose theme.
- Screens use the full display edge to edge. Corners follow your phone's screen shape where the phone reports it.
- The navigation bar area matches the screen background, so the bottom edge looks clean.
- The Settings and Help screens use slightly narrower side margins, so more of each row is visible.
- The layout adapts to phones and tablets.
- The app follows your phone's rotation lock.

### 9. Help when you need it

- **Help & feedback:** suggest a feature or report a bug. It opens a pre-filled email that includes your device details.
- **About:** shows the version of Byte Rate you have installed.
- **Email:** sdcgroupofficial@gmail.com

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
| Start on boot | Optional | Starts monitoring again after a restart |
| Install unknown apps | Only for in-app updates | Lets Byte Rate install a new version you downloaded from inside the app. Not needed if you update through an app store |

---

## How to Get Started

1. Open Byte Rate and turn on **Enable indicator** at the top of the Home screen.
2. Allow notifications when asked. Your speed appears in the status bar right away.
3. Open **Settings → Display & units → Notification settings** and choose your speed units, data units, and the speed shown in the icon.
4. Tap **Usage access** and grant it for the most accurate daily numbers.
5. Turn on **Start on boot** so monitoring resumes after a restart.
6. Tap **Disable battery optimizations** so Android doesn't pause Byte Rate.
7. Pick a theme in **Settings → General → Choose theme**.
8. When an update is available, tap **Update Now**, then **Install Now** when the download finishes.
9. To stop everything quickly, tap **Quit** in the top bar.

---

## Troubleshooting

**The speed isn't showing in the status bar**
- Make sure **Enable indicator** is on.
- Make sure notifications are allowed for Byte Rate in your phone's settings.
- If the indicator shows dashes (-) and a star, Byte Rate is locked because an update is overdue. Install the latest version.

**Daily data looks wrong**
- Grant **Usage access** for accurate totals.
- Without it, usage is estimated from the time Byte Rate started tracking that day.

**The indicator stops after a while**
- Turn off battery optimization for Byte Rate.
- Turn on **Start on boot** so it returns after a restart.
- Some phone makers add extra background limits. Check your phone's battery settings for Byte Rate.

**The update pop-up keeps coming back**
- This is expected until you update. Tap **Update Now**, or install the latest version from your app store.

**Install Now doesn't install**
- Allow installs from Byte Rate when Android asks. You can also open your phone's "Install unknown apps" settings and allow it for Byte Rate, then try again.

**Long numbers are cut off in the notification**
- Values that are too long end with "…". Use a shorter unit (for example, MB/s instead of KB/s) so they fit.

**The header won't open in Settings**
- Scroll the Settings page to the top first. The header only opens from the top.

**I tapped Quit by accident**
- Turn **Enable indicator** back on at the top of the Home screen.

---

## Support & Feedback

Found a bug or have an idea? We'd like to hear it.

📧 **Email:** sdcgroupofficial@gmail.com

You can also use **Help & feedback** in the app. It fills in your device details for you.

---

## License

This project is provided as-is. See the LICENSE file for details.

---

## Credits

Made with ❤️ from India by SDC Group
