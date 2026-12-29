# Installing Zendesk Watcher

Downloads and release notes for Zendesk Watcher.

Zendesk Watcher sits in the Windows tray and notifies you about new unassigned tickets in the groups you pick, about
changes on your own tickets, and about clients waiting on colleagues' tickets while those colleagues are off work or away.
Prefer one small window to notifications? The **Radar** lists what needs you, instead of notifications or beside them.

1. **Download** the installer:
   [ZendeskWatcherApp-win-Setup.exe](https://github.com/optidada/zendeskwatcher-releases/releases/latest/download/ZendeskWatcherApp-win-Setup.exe)
   (always the newest version; release notes on the [latest release](https://github.com/optidada/zendeskwatcher-releases/releases/latest) page). No GitHub account needed.
2. **Run it.** If Windows still says *"Windows protected your PC"*, click **More info → Run anyway**.
3. **Allow the .NET install if asked.** If your PC doesn't have the .NET 10 Desktop Runtime yet, Setup installs it,
   which asks for admin rights once. If you can't approve that, ask IT to install the
   *.NET 10 Desktop Runtime (x64)*.
4. **Sign in.** Settings opens with a short guide. Enter the subdomain (the part before `.zendesk.com` in the address you
   use for Zendesk), click **Sign in** and sign in with your usual company login.
5. **Follow the guide:** tick the groups you work in (up to 5), then clients, products, which notifications you want,
   colleagues you cover, notifications or the Radar, and the app theme. Settings save by themselves; close the window when you're done.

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
- **Small photos on a new ticket** show which colleagues have it open in Zendesk right now; a pencil means they're editing it.
- **Optimizely incidents** and ongoing maintenance from the status site show on the Radar, and major incidents notify you once. Switch it off under
  Notifications → Look.
- **Sharing your screen?** Others don't see your notifications or the Radar, and screenshots leave them out too. To show
  the app to someone, switch that off under Notifications → Behavior.
- Right-click the app in the taskbar or the Start menu for *Catch up*, *Pause notifications* and *Settings*.
- **Drag** a notification anywhere to keep it: it stays there until you close it. A right-click closes one, a
  middle-click closes all.
- Set your working hours under General: outside them, notifications wait for your Catch up.
- New tickets have a soft chime; the rest are silent at first. Pick sounds and the volume under Notifications → Sound.
- Wondering why you got a notification, or didn't? Settings → **How it works** explains the rules.

**Problems or ideas?** *Send feedback* (tray menu, or Settings → General → Updates & feedback): write your message, and
it's emailed to Daniel Dahlin from your Outlook, with your log attached if you like (it helps when something doesn't
work). Or tell him on Teams.

**Uninstall:** Windows Settings → Apps → Zendesk Watcher. It asks first whether to keep your settings or delete everything the app saved, and you can still cancel.
