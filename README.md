# Forget Me Not

**Turn your class syllabi into calendar events, with reminders before every due date.**

Drop in a syllabus (PDF, Word or text), check the dates it finds, pick when you want to be reminded, and download a calendar file for Outlook, Google Calendar or Apple Calendar.

👉 **Open the app: https://charredpixel.github.io/forget-me-not/**

Nothing to install and no account needed. It works on a computer, tablet or phone.

![The start screen: drop a PDF or Word syllabus to begin](docs/start-screen.png)

## What it does

- **Reads your syllabus.** Import `.pdf`, `.docx` or `.txt` files, or paste text. It finds assignments, quizzes, exams and other dates, and tags each one with its course.
- **Lets you review everything.** Fix titles, dates and times, mark items as turned in, and add anything it missed. Items it isn't sure about are flagged for a look.
- **Shows your semester.** Month, week and whole-semester views, color-coded by course, with a heatmap that shades each day by how much of your grade is due.
- **Reminds you before things are due.** Choose how far ahead each kind of item gets reminders, save your favorite setups as presets, and skip breaks and holidays.
- **Tracks grades and workload.** Add category weights to see what matters most and where the heavy weeks are.
- **Exports to your calendar.** One combined `.ics` file, or one file per course so each class gets its own calendar and color. You can also print or **Save as PDF** for a paper planner.
- **Keeps you company.** A capybara companion hangs out while you work, and **Capybara Dash** is a small game where you jump over overdue assignments and pop quizzes on a semester run.

![Reviewing the dates found in three made-up course syllabi](docs/review.png)

![The calendar view, color-coded by course](docs/calendar.png)

## Quick start

1. Open https://charredpixel.github.io/forget-me-not/
2. Drop in your syllabus, or click to choose it. Add more than one course if you like.
3. Name your classes and look over the dates it found.
4. Set your reminders.
5. Go to **Export**, choose your calendar app, and download the `.ics` file.
6. Import it into your calendar (see below).

Not sure how it will look? The Export page has a **test file** with a few sample events, so you can try importing into a throwaway calendar first.

## Importing into your calendar

**Outlook (web or new Outlook):** Calendar › Add calendar › Upload from file, then choose the `.ics` and which calendar to put it in.
**Classic Outlook for Windows:** File › Open & Export › Import/Export › Import an iCalendar (.ics) file.

**Google Calendar** (on a computer): Settings › Add calendar › Create new calendar, then Settings › Import & export › Import. Google ignores alerts inside calendar files, so Forget Me Not adds each reminder as its own small event. Set that calendar's event notifications to 0 minutes so they pop up on time.

**Apple Calendar:** on a Mac, File › Import. On an iPhone or iPad, AirDrop or email the file to yourself, open it and tap **Add All**.

Phones generally can't import calendar files directly, but once you import on a computer, the events sync to your phone's calendar app.

## Your data stays with you

- Everything runs in your browser. Your syllabi and assignments are **never uploaded** to a server.
- Your work is saved in this browser automatically. To move it to another computer or keep a backup, use **Save** to download a `.fmn` planner file, and **Open** it later (or drop it onto the app).
- Clearing your browser data will erase the saved copy, so keep a `.fmn` file if it matters.

![Capybara Dash, the built-in mini game](docs/capybara-dash.png)

## For developers

The whole app is one self-contained file, [`index.html`](index.html), served by GitHub Pages. The screenshots above were made from fictional syllabi for made-up courses.
