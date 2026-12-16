# Forward 2027 — Conference Schedule

A responsive, single-page conference programme for a two-day technology conference. Visitors can switch between Day 1 and Day 2, compare sessions across three parallel tracks, and open a session to read its speaker, time, room, track, and description.

## 1. Prerequisites

This project is a static website. It does not need a JavaScript runtime, package manager, build tool, backend, database, or API key.

| Requirement | Version / requirement | Why it is needed |
|---|---|---|
| Git | 2.40 or later (only when cloning) | Downloads the repository. |
| Web browser | Chrome 37+, Firefox 98+, Edge 79+, or Safari 15.4+ | Runs the HTML, CSS, and JavaScript, including the native dialog element. |
| Operating system | Windows 10+, macOS 12+, or a current Linux distribution | Any operating system that can run a supported browser is suitable. |

No Node.js, npm, yarn, pnpm, Python, Java, or other language runtime is required to open the site directly. No package installation is required.

## 2. Environment variables and configuration

**No environment variables are required.** The application does not read `.env` files, credentials, API keys, or server-side configuration. There are no values to obtain from an external service.

The conference sessions and their descriptions are demonstration content written directly in `index.html`.

## 3. Clone the repository

Open a terminal (Command Prompt, PowerShell, Terminal, or a Linux shell) and run:

```bash
git clone <repository-url>
```

Replace `<repository-url>` with the clone URL shown on the repository's Git hosting page. Then enter the project directory:

```bash
cd <repository-folder>
```

The `index.html` and `README.md` files should be in the project directory. If you downloaded the repository as a ZIP instead, extract it and open the extracted project folder.

## 4. Install and run

There are no dependencies to install and no build step.

**Option A — open directly (quickest)**

1. Open the project folder.
2. Double-click `index.html`.
3. Choose Day 1 or Day 2.
4. Select **Session details** on any session to open its information.

**Option B — run a local web server (optional)**

If you prefer to view the site over localhost, install Python 3.11 or later and run this from the project directory:

```bash
python --version
python -m http.server 8000
```

On some Windows installations, use `py` instead of `python`:

```powershell
py -3 --version
py -3 -m http.server 8000
```

Open this address in your browser:

```text
http://localhost:8000
```

To stop the local server, return to the terminal and press `Ctrl+C`.

## 5. Project structure

```text
conference_schedule/
├── index.html   # Complete application: page structure, styles, session data, and interactions
└── README.md    # Setup, usage, accessibility, and limitation notes
```

All application code is contained in `index.html`. There are no third-party libraries, external assets, or build configuration files.

## 6. How to use the schedule

1. The page opens on Day 1.
2. Use the Day 1 and Day 2 buttons to switch between conference days.
3. On a wide screen, sessions for the same time are displayed in three parallel columns: Build, Discover, and Connect.
4. On a screen 700 pixels wide or narrower, the parallel columns become a vertical list. Sessions appear in Track 1, Track 2, then Track 3 order.
5. Select **Session details** to view the session description, speaker, time, room, and track.
6. Close the dialog with its Close button, by pressing `Escape`, or by clicking the backdrop. Focus returns to the session button that opened it.

## 7. Responsive behaviour

Above 700px, each time slot uses a three-column grid for the parallel tracks. At 700px and below, the track headings are hidden and the sessions are displayed as a single vertical list within each time slot. Track labels remain visible on each session card, so visitors can still identify the track. At narrow widths, including 320px, the layout uses one column rather than requiring horizontal scrolling.

This approach keeps all simultaneous sessions available on small screens without squeezing three columns into an unreadable layout or hiding sessions. The DOM order follows the visual reading order.

## 8. Accessibility and keyboard use

- Use `Tab` and `Shift+Tab` to move between interactive controls.
- Use `Enter` or `Space` to activate buttons.
- Day buttons expose the selected state through `aria-pressed`.
- The skip link moves directly to the schedule.
- Interactive controls have a visible keyboard focus outline.
- Session details use the native HTML `<dialog>` element. The modal dialog supports focus handling and closes with `Escape`.
- The dialog has an accessible name and description. When it closes, focus returns to the button that opened it.
- The page uses semantic headings and landmarks and respects reduced-motion preferences.

## 9. Troubleshooting

**The page does not open correctly**

- Confirm that `index.html` exists in the folder you opened.
- Try a current version of Chrome, Firefox, Edge, or Safari.
- If your browser restricts local files, use the optional local web server in Section 4.

**Session details do not open**

- Use Chrome 37+, Firefox 98+, Edge 79+, or Safari 15.4+, which support the native HTML `<dialog>` element.
- Enable JavaScript for the page; the day switcher and session dialog rely on JavaScript.
- Reload the page and try the session button again.

**The local server address does not load**

- Confirm that the server command is still running in the terminal.
- Make sure you started the command from the directory containing `index.html`.
- Check that port `8000` is not already being used by another application. If it is, start the server with another port, for example `python -m http.server 8001`, and visit `http://localhost:8001`.

## 10. Known limitations and things this project does not do

- The programme is sample content for demonstration, not a verified real-world conference schedule. Dates, session titles, speakers, rooms, and descriptions should be replaced with confirmed event information before publication.
- The schedule is read-only. Visitors cannot register, book a session, save favourites, add calendar events, or submit feedback.
- There is no backend, API, database, authentication, or user account system.
- Changes made to `index.html` are source-code edits; there is no content-management interface.
- The application does not automatically convert time zones. The footer states that all times are local.
- There is no automated test suite or build pipeline included in this repository.
- The application depends on browser support for native HTML `<dialog>` and JavaScript for its interactive features.

These are the known boundaries of the current project, not features that are silently assumed to exist.

## 11. Updating the conference content

To change the demonstration programme, edit `index.html`:

- Update the session cards in the two day panels.
- Update the matching entries in the `sessionInfo` JavaScript object. The value of each `data-session` attribute must match a key in that object.
- Keep the day panel IDs and day button `data-day` values aligned if you add or remove days.

After saving the file, refresh the browser to see the changes.
