# MINI_Project
<div align="center">

# DSA Practice Tracker

**Log every problem. Keep your streak. Know when you're placement ready.**

A simple, responsive web app to track your data structures and algorithms practice.
One file. No build step. No dependencies.

![Built with](https://img.shields.io/badge/built%20with-HTML%2C%20CSS%2C%20JS-2a63d6?style=flat-square)
![No dependencies](https://img.shields.io/badge/dependencies-none-17844f?style=flat-square)
![Responsive](https://img.shields.io/badge/responsive-mobile%20%2B%20desktop-a96800?style=flat-square)

</div>

---

## Features

| | Feature | What you get |
|---|---|---|
| 🏠 | **Dashboard** | Solved count, current streak, today's goal, readiness score, difficulty and platform breakdown, recent problems |
| ➕ | **Add problem** | Name, platform, difficulty, topic, status, date, link and notes |
| 📋 | **Problem list** | Search and filter by difficulty, platform, topic and status. Edit or delete any entry |
| 📊 | **Progress analytics** | Problems solved per week, plus counts by topic, difficulty and platform |
| 🔥 | **Daily streak** | Current and longest streak, a 26-week activity calendar, and an adjustable daily goal |
| 🎯 | **Placement readiness** | A score out of 100 with tips on what to practise next |

Also included: light and dark theme (follows your device), a bottom tab bar on phones, and a **Preview with sample data** button so you can explore before adding anything.

## Quick start

1. Download `index.html`.
2. Open it in any modern browser.
3. Click **Add problem** and log your first one.

That's it.

## Placement readiness score

The score is out of 100 and is built from four parts:

| Part | Points | Full marks at |
|---|---|---|
| Problems solved | 30 | 200 problems |
| Medium and hard | 30 | 100 medium and 30 hard |
| Topic coverage | 25 | 5 problems in each of 14 topics |
| Consistency | 15 | 20 active days in the last 30 |

| Score | Level |
|---|---|
| 80 and above | Interview ready |
| 60 to 79 | Nearly ready |
| 35 to 59 | Building up |
| Below 35 | Getting started |

> The targets are a practice guide, not a prediction. Companies also look at aptitude, projects, CS fundamentals and communication.

You can change the targets in the `readiness()` function inside `index.html`.

## Your data

Problems are saved in your browser's local storage.

- They stay on the device and browser where you added them.
- Clearing site data deletes them.
- There is no sync between your phone and laptop.

## Deploy for free

**GitHub Pages**

1. Create a repository and upload `index.html`.
2. Go to **Settings → Pages**.
3. Choose the `main` branch and save. Your tracker is live at `https://<your-username>.github.io/<repo>/`.

**Netlify or Vercel**

Drag the folder containing `index.html` onto the dashboard.

## Customise

Everything lives in `index.html`.

| To change | Look for |
|---|---|
| Platforms | `PLATFORMS` |
| Topics | `TOPICS` |
| Colours and fonts | `:root` block at the top of the `<style>` |
| Readiness targets | `readiness()` |
| Default daily goal | `goal` |

## Tech

Plain HTML, CSS and JavaScript. The page loads the Inter and Space Grotesk fonts from Google Fonts and falls back to system fonts when offline.

## Roadmap ideas

- Export and import your data as a file
- Revision reminders for problems marked Revise
- Company-wise problem tags

---

<div align="center">

Built to make daily practice a habit. Happy coding.

</div>
