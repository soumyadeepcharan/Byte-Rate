# Byte Rate v2.1.0

🎉 **Byte Rate v2.1.0 adds in-app update checks and installs, smoother background monitoring, and a few visual and permission refinements.**

---

## Highlights Since v2.0.0

- Byte Rate now checks for new versions and can download and install them from inside the app.
- Reminders keep you informed, with a 6-day window to update before the app locks.
- Monitoring uses less work in the background.

---

## What's New

### 🔄 Automatic update checks
- Byte Rate checks for a newer version when you open the app, when your phone gets back online, after a restart or an app update, and at most once a day.
- There is no manual "Check for updates" button in this release.

### ⬇️ Update inside the app
- **Update Now** downloads the new version with a progress bar.
- **Pause**, **Resume**, and **Cancel** are available during the download, from the pop-up or the notification.
- Downloads keep going in the notification if you leave the app.
- **Install Now** opens the installer once the download is finished.
- If you installed Byte Rate from an app store, **Update Now** opens that store's page instead.

### 🔔 Update reminders and a 6-day grace period
- When an update is found, a notification and a pop-up appear. You can choose **Later** and update within 6 days.
- Reminders appear up to three times a day: morning, midday, and evening.

### 🔒 Locked state after the grace period
- If the update is not installed within 6 days, Byte Rate locks until you install the latest version.
- The update pop-up can no longer be dismissed.
- The speed indicator shows dashes (-) and a star icon instead of speeds.
- Your settings are kept.

### 🚀 Start on boot also refreshes updates
- After a restart or an app update, Byte Rate sets up its update checks and reminders again.

### 🔐 Install permission for in-app updates
- Byte Rate asks Android for permission to install apps only when you choose an in-app update. Allow it when asked, or update through your app store instead.

---

## Improvements

### ⚡ Lighter background work
- The status bar notification is only redrawn when the speed, icon, or data values actually change.
- Data usage totals refresh at most every 15 seconds, instead of every second.
- The Wi-Fi interface is looked up once and reused.

### 🔔 Notification permission on first launch
- The app asks for notification permission the first time you open it, so the indicator is ready to use sooner.

### 🔤 Clearer title
- The screen title uses a larger, semibold style for better readability.

---

## Under the Hood
- New update system with its own update checks, reminders, download service, and notification channels.
- Update information is read from a version file hosted with the project. The release workflow publishes this file automatically.
- Installed updates are shared through a secure file provider.
- Version bumped to **2.1.0** (version code 3).

---

## Changes to Know About
- If an update is not installed within 6 days, the speed indicator stops showing speeds until the latest version is installed.
- Installing an update from inside the app needs permission to install unknown apps. Updates from an app store don't need it.
- Pull-down on the settings header still only works when the page is scrolled to the top.

---

## Compatibility
- Requires **Android 8.0 (Oreo)** or newer.
- Device-matched corners need **Android 12** or newer. Older versions use the standard corner.
- Updates need an internet connection.

---

## Upgrading
- Install v2.1.0 over v2.0.0. Your settings are kept.
- The first time you open v2.1.0, you may be asked for notification permission.

Thanks for using **Byte Rate**! 🚀
