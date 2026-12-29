# Mine · Android preview 0.6

[Download Mine.apk](https://github.com/Sarth-a-k/Mine/raw/refs/heads/main/Mine.apk)

A personal task board with hanging cards, a Pomodoro timer and a resizable home-screen widget. Test build for phones and tablets running Android 8 or newer with a current Android System WebView. Install over a previous version to keep your tasks.

1. Download and open the APK on your phone. Android may ask you to allow installs from your browser.
2. Launch **Mine** and add a task. New installations start empty. Upgrades retain existing cards, including any old examples. Each fresh launch picks a room at random. Pomodoro opens over the active board. A single room animation takes you back through the Sunroom door, Night Room photograph or Hallway rug. Reduced motion skips the transitions.
3. Long-press an empty spot on your home screen, choose **Widgets**, then **Mine → Open tasks**. Drag it onto the screen.
4. Use the arrows to page through open tasks, tap **+** to start a card or tap the list to open the app.

### Personal

Tap **Personal** beside Pomodoro for a self-paced 112-day study plan. Tap the landscape to switch character scenes. Use **Roadmap** to jump between days. Notes and checkmarks are saved separately from your task board.

### Focus companions

Tap the character above **Plan your walk** to choose one of ten companions. Mine remembers your choice. The timer uses the same setup for a standalone walk and for focus time attached to a task. On a break the duck takes over, then your companion returns. You can close a task even while it is swinging forward.

### Reminders

Open **Reminders**, turn on **Ring every three hours**, choose whether to include open tasks, and save. Allow notifications and **Alarms & reminders** when prompted. Choose a system alarm or a local audio file. Set your device's alarm volume. Expand **Alarm sound** and tap **Test in 1 minute** and swipe Mine away to test background playback. The test lasts five seconds. Regular alarms play for up to 30 seconds and have a Stop action in the notification.

Each open task rings every three hours from creation, even overnight. Marking it complete or incomplete stops future reminders. Android schedules the next alarm even when Mine is closed and restores the schedule after reboot and unlock. Force-stopping the app, restricting background activity or revoking permissions can prevent alarms. Reopen Mine after a force-stop.

### Daily practice

In **Reminders**, expand **Daily practice**. Enter a public Codeforces or LeetCode handle or profile link and daily goal for each. Save and check the displayed counts. When alarms are enabled, Mine checks at 9 AM, noon, 3 PM, 6 PM, 9 PM, midnight and 3 AM in device time. It rings for outstanding goals. A new day starts at midnight. Each distinct accepted problem counts once per platform per day. Verified shortfalls roll over.

The app sends the handles directly to the corresponding platforms for public results. Network errors can leave stale counts. LeetCode's unofficial feed only shows recent acceptances. Use **Correct a day** for missing history. A manual total overrides automatic counts until you save a blank count for that date.

Tasks stay on this device. Widget and alarm notifications may show titles. Clearing app storage or uninstalling removes your tasks. Desktop sync is not included. This build uses a local Android test signing key.

This repository hosts the installable preview. Artwork belongs to its respective creators.
