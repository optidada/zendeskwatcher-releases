# Installing ZDWatcher

Downloads and release notes for ZDWatcher.

ZDWatcher sits in the Windows tray and notifies you about new unassigned tickets in the groups you pick, about
changes on your own tickets, and about clients waiting on colleagues' tickets while those colleagues are off work or away.
Prefer one small window to notifications? The **Radar** lists what needs you, instead of notifications or beside them.

1. **Download** the installer:
   [ZendeskWatcherApp-win-Setup.exe](https://github.com/optidada/zendeskwatcher-releases/releases/latest/download/ZendeskWatcherApp-win-Setup.exe)
   (always the newest version; release notes on the [latest release](https://github.com/optidada/zendeskwatcher-releases/releases/latest) page). No GitHub account needed.
2. **Run it.** If Windows still says *"Windows protected your PC"*, click **More info → Run anyway**.
3. **Allow the .NET install if asked.** If your PC doesn't have the .NET 10 Desktop Runtime yet, Setup installs it,
   which asks for admin rights once. If you can't approve that, ask IT to install the
   *.NET 10 Desktop Runtime (x64)*.
4. **Choose how to start.** A welcome window opens. Pick a theme, and notifications, the Radar or both.
5. **Click "Automatic"** and sign in with your usual company login. The app picks your groups, priorities and
   colleagues to cover from your recent tickets, and starts.
   Or click **Manual** to go through the settings step by step. You can change everything later in Settings.

That's it. The app starts with Windows and has a shortcut on your desktop (you can turn both off under General). It updates itself: a new version installs
by itself when you're not busy, and what's new is shown at most once a week.

**Tips**

- Click the tray icon to open Settings. Right-click it for *Catch up*, *Pause notifications*, *Show notifications again* and more.
- Tray icon: green = watching (hover for how many unassigned tickets are waiting), amber = Windows says you're busy,
  small "Zzz" = paused, gray = not signed in or a problem (hover for details). Notifications wait while you're busy or paused.
- **Catch up** greets you when the app starts and when your working day starts: what still needs you since you stopped
  working last time. Ctrl+Alt+Z any time; Ctrl+Alt+P pauses or resumes notifications.
- **Take it** on a new-ticket notification assigns the ticket to you and opens it; **▾** next to it suggests a colleague.
- Point at the **history icon** on a notification to see the ticket's timeline: who did what, and when.
- **The Jira logo** on a ticket means it has Jira issues: point at it to see their titles and statuses, click one to open it.
- **Star** a client (★ on the client line) to hear about all their tickets in that group, whoever has them.
- **Small photos on a new ticket** show which colleagues have it open in Zendesk right now, or are reading its messages on the
  Radar; a pencil means they're editing it.
- Want the Radar out of the way? Dock it, and let it **hide until you point at it** (Notifications → Behavior).
- **Optimizely incidents** and ongoing maintenance from the status site show on the Radar, and major incidents notify you once. Switch it off under
  Notifications → Look.
- **Sharing your screen?** In a call, others don't see your notifications or the Radar. The app knows you're in one when
  your microphone or camera is in use. To show the app to someone, switch that off under Notifications → Behavior.
- Right-click the app in the taskbar or the Start menu for *Catch up*, *Pause notifications* and *Settings*.
- **Drag** a notification anywhere to keep it: it stays there until you close it. A right-click closes one, a
  middle-click closes all.
- Set your working hours under General: outside them, notifications wait for your Catch up. Your Zendesk time zone is there too.
- New tickets have a soft chime; the rest are silent at first. Pick sounds and the volume under Notifications → Sound.
- Wondering why you got a notification, or didn't? Settings → **How it works** explains the rules.

**Problems or ideas?** *Send feedback* (tray menu, or Settings → General → Updates & feedback): write your message, and
it's emailed to Daniel Dahlin from your Outlook, with your log attached if you like (it helps when something doesn't
work). Or tell him on Teams.

**Uninstall:** Windows Settings → Apps → ZDWatcher. It asks first whether to keep your settings or delete everything the app saved, and you can still cancel.
