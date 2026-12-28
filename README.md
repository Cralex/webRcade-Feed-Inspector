# webЯcade Feed Inspector

A lightning-fast, client-side companion web app for analyzing and exploring **[webЯcade](https://www.webrcade.com/)** ROM feeds. 

Runs entirely in your browser with no backend servers or remote database required. Your feed data stays private and is processed 100% locally on your machine.

---

## Features

*   **Multi-Format Support:** Upload raw `.json` files, or drop `.zip` archives / Base64-encoded feed files, including combinations of the two (such as a Base64-encoded `.zip`).
*   **Library Dashboard:** Instantly view total game counts, categories, and unique emulated systems.
*   **Game Browser:** Search every game and filter by system, emulator, category, ROM host or artwork host. Click a chart segment, heatmap day or system row to see the games behind it.
*   **Feed Audit:** Find problems that keep games from showing up in webЯcade, games missing artwork or descriptions (with completeness by system), and likely duplicates. Games you've listed in several categories on purpose are kept separate.
*   **CSV Export:** Save any filtered game list or audit list as a spreadsheet file.
*   **Remember Feed (optional):** Keep a copy of your feed in your browser and reopen it automatically next time. Off by default, and you can delete the copy whenever you like.
*   **Interactive Charts:** 
    *   **Games by System:** Every console/system in your feed, ranked by number of games.
    *   **Timeline:** Games added per month, total library size over time, and a daily activity grid for the past year or any earlier year.
*   **🎲 Random Game Roulette:** Can't decide what to play? Pulls a random game with its thumbnail, system badge, and description, with a button to reshuffle.
*   **Recent Additions & System Breakdown:** Detailed tabs highlighting recently added titles and comprehensive system-by-system inventories, with a count for each emulator.

---

## Built With

*   **[Tailwind CSS](https://tailwindcss.com/)** — Utility-first styling & dark mode UI.
*   **[Alpine.js](https://alpinejs.dev/)** — Lightweight reactive state management and tab navigation.
*   **[Chart.js](https://www.chartjs.org/)** — Dynamic analytical graphs and visualizations.
*   **[JSZip](https://stuk.github.io/jszip/)** — Client-side `.zip` archive extraction.

Made using Gemini to get things started quickly. Bugs are likely. Pull requests welcome!
