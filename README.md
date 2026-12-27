<p align="center"><img src="images/icon.webp" width="96" alt=""></p>
<h1 align="center">DeskMate</h1>
<p align="center">Your desktop, put to work.</p>
<p align="center"><a href="https://aura-web-weld-beta.vercel.app/apps/deskmate">Website</a> · <a href="https://github.com/Vikram2921/Desk-mate/releases/latest">Download</a> · <a href="https://github.com/Vikram2921/Desk-mate/releases">What is new</a> · <a href="https://aura-web-weld-beta.vercel.app/apps">All apps of the Aura family</a></p>

<img src="images/desk-glass.webp" width="100%" alt="A Windows desktop with DeskMate: the day, an agenda, code projects, a chat, commits, local servers and habits as glass widgets">

DeskMate lays widgets out behind your windows: your day, your projects, your habits and a quick question to an AI. Close a window, and there they are.

## Download

Get the newest installer from the [releases page](https://github.com/Vikram2921/Desk-mate/releases/latest):

- `DeskMate_*_x64-setup.exe`: the normal installer
- `DeskMate_*_x64_en-US.msi`: if you prefer Windows Installer packages

You need Windows 10 or 11, 64-bit. The WebView2 Runtime is usually there already; the installer adds it if it is missing.

The installer is not signed yet, so Windows may show a SmartScreen message. Choose **More info** and **Run anyway** only if you downloaded it from the releases page above.

## Start

1. Install DeskMate and open it from the Start menu.
2. Right-click the desktop and add a widget.
3. Choose **Edit layout** to move and resize widgets on the grid.
4. Open the settings for the look, spaces, screensaver, accounts, AI, Aura and backups.

## What it can do

### Your day

<p><img src="images/widget-home.webp" width="270" alt="Smart Desktop with the weather, the next task and the hours of the day"> <img src="images/widget-agenda.webp" width="270" alt="The agenda with the tasks of today"></p>

- **Smart Desktop**: the sky outside, what comes next and the hours ahead
- **Agenda**: tasks for today and the days ahead, with reminders
- **Habit tracker**: daily habits with streaks and a map of your year
- **Remaining Days**: days left in the month, the year or until a date you choose
- **Mail**: your Gmail or Outlook messages

### Think and find

<p><img src="images/widget-ask.webp" width="270" alt="AI quick ask with a question about Git and the answer"> <img src="images/widget-mindspace.webp" width="270" alt="MindSpace with a flight, an invoice, a note and a piece of code"></p>

- **AI quick ask**: ask ChatGPT or Claude from your desktop
- **MindSpace**: drop notes, links, tickets, invoices and files; they are read, sorted and linked
- **Search**: apps, thoughts, tasks, bookmarks and more with Alt+K
- **Recorder**: voice notes from your microphone

### For developers

<p><img src="images/widget-servers.webp" width="270" alt="Local servers with their ports, programs and projects"> <img src="images/widget-projects.webp" width="270" alt="Dev projects with branches and changed files"> <img src="images/widget-git.webp" width="270" alt="The newest commits of a repository"></p>

- **Local servers**: the ports in use on your computer, with a button to stop them
- **Dev projects**: your code folders with their branch and unsaved changes
- **Git**: commits, pull requests, issues and files on GitHub
- **Custom Code**: your own widget, made with HTML and CSS

### Close at hand

Apps, App Folder, Folder, Shortcut, Bookmarks and Bluetooth.

## Looks

Every widget shares one design, in dark, light or glass. The glass shows your wallpaper and matches the Aura Dock. You can also change the colour, corners and text of a single widget.

<p><img src="images/desk-dark.webp" width="49%" alt="The desktop with dark widgets"> <img src="images/desk-light.webp" width="49%" alt="The desktop with light widgets"></p>

The screensaver opens on your own wallpaper, your pictures or a painted scene, with the clock, the weather and even your widgets.

<img src="images/screensaver.webp" width="100%" alt="The screensaver with a large clock over mountains and a lake">

## Together with Aura

[Aura](https://aura-web-weld-beta.vercel.app) is a companion for Windows that lives at the top of your screen. DeskMate works without it. When both are on the same PC, DeskMate offers to link them, and your widgets show your tasks, reminders, events, notes, memories and timers from Aura. DeskMate only reads from Aura, and you choose what each widget may show.

<img src="images/page-aura.webp" width="70%" alt="The Aura page in the settings, with a switch for each kind of data">

## Using the AI

DeskMate asks for no API key. It uses ChatGPT through Codex or Claude through Claude Code, when one of them is installed and signed in on your computer. Without them, everything else still works. **Settings, AI** shows what is connected.

## Privacy

- Your widgets, tasks, habits and settings are saved on your own computer.
- What you ask the AI goes to the ChatGPT or Claude you signed in to.
- Weather, Gmail, Outlook and GitHub are contacted only when you use or connect them.
- A backup can contain the access tokens of connected accounts. Keep it private and do not share it.

## Start with Windows

You can let DeskMate start with Windows in the settings. It then adds an entry to the Windows Task Scheduler, and removes it when you turn this off.

## Uninstall

Open **Settings > Apps > Installed apps > DeskMate > Uninstall** in Windows.

## License

MIT. See [LICENSE](LICENSE).
