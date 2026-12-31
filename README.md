# Student Work Aid Attendance

A private, admin-only web app that replaces the school's paper sign-in sheets for the
"work aid" program. Instead of filling in a sheet by hand each day, a supervisor keeps one
reusable master list of students, picks a date, and ticks off who attended — then downloads
a clean, printable attendance sheet. Records are organised under whatever title the supervisor
chooses (for example "GST", "Mathematics course" or "Library Duty"), each with its own dates
and the students who came on those dates.

## Key features

- **Login with admin access control** — email + password sign-in via Firebase Authentication.
  Only accounts that also exist in the `admins` list can get in; anyone else is told
  _"This account is not a registered admin."_
- **Dashboard of stored records** — create a record by typing a title, and see all your saved
  records in one place.
- **Master student list** — add every student once, then reuse them as the daily tick-list.
  Deleting a student never changes past records (they keep a copy of the names).
- **Daily attendance records with a checklist** — pick any date, tick the students who attended,
  and save. Each date can be viewed, edited or deleted. If a date already has a record, the app
  offers to edit it instead of creating a duplicate.
- **PDF export** — download a landscape A4 attendance sheet for a record: student names down the
  side, each recorded date across the top, and a tick where a student attended.
- **Owner-only admin tools** — the owner can add, disable or remove other admins, and browse every
  admin's records in a read-only view. Regular admins only ever see their own records.

## Pages overview

- **`index.html`** — the login page (public).
- **`dashboard.html`** — your home; lists your stored records and lets you create a new one.
- **`students.html`** — the master student list (add, rename, remove, search).
- **`record.html`** — a single record (one title): its recorded dates, create/edit a daily record, rename/delete, and print.
- **`add-admin.html`** — add, disable or remove admins _(owner only)_.
- **`all-admins.html`** — browse every admin's students and records in a read-only view _(owner only)_.
- **`migrate.html`** — a one-time tool that converts old month records into titled records _(owner only)_.
- **`about.html`** — a short description of the app.

## Tech stack

- **Plain HTML, CSS and vanilla JavaScript** — no framework, and **no build step**. Everything runs
  as-is in the browser, and JavaScript is organised with native **ES modules**.
- **Firebase Authentication** (email + password) for sign-in.
- **Cloud Firestore** for data storage, protected by security rules.
- **jsPDF + jspdf-autotable** (loaded from a CDN) for the PDF export.
- **Google Fonts** (Fraunces and Manrope) for typography, and inline SVG for icons.

## Project structure

```
studentWorkAid/
├─ index.html            # Login page
├─ dashboard.html        # Home: stored records + add record
├─ students.html         # Master student list
├─ record.html           # Single record (a title) page
├─ add-admin.html        # Add / disable / remove admins (owner only)
├─ all-admins.html       # Browse every admin's data (owner only)
├─ migrate.html          # One-time months → records converter (owner only)
├─ about.html            # About page
├─ images/               # School logo assets
├─ css/
│  └─ style.css          # All styles; colours are CSS variables at the top
└─ js/
   ├─ firebase-config.js # Firebase setup (you put your own project config here)
   ├─ config.js          # App-wide settings (school name, program name, logo, PDF name)
   ├─ auth.js            # Sign in/out, admin check, page guard
   ├─ ui.js              # Shared helpers: navigation, toasts, dialogs, date formatting
   ├─ students.js        # Students page logic
   ├─ records.js         # Dashboard: list + create records
   ├─ record.js          # Record page: dates, create/edit/delete, rename, print
   ├─ admins.js          # Owner tools: manage admins + browse all
   ├─ migrate.js         # One-time conversion of old months into records
   └─ pdf.js             # Builds the attendance PDF
```

## Try It Out (Demo Access)

This app is **private and admin-only**, so you cannot use it without an account — every page
checks that you are a registered admin before it will open. A shared demo account is provided so
you can look around:

| Field    | Value                  |
| -------- | ---------------------- |
| Name     | `GitHub User`          |
| Email    | `githubuser@gmail.com` |
| Password | `987654`               |

> **Please note:** this is a shared demo account for exploring the app. Other visitors can change
> or reset its data at any time, so **do not enter any real student information**. Treat it as a
> sandbox.

## How to use it

1. **Sign in.** Open the app and enter the demo details above. Any name you type is used to greet
   you on the dashboard.
2. **Create a record.** On the dashboard, type a title (for example `GST`) in the **Add Record** box
   and press **Create record**. It appears under **Stored Records**.
3. **Add students.** Open the **Students** page and add the names you'll be ticking off. This master
   list is reused for every record, so you only type each name once.
4. **Take daily attendance.** Open a record, pick a date under **Create Daily Record**, tick the
   students who attended, and press **Save record**. Add as many dates as you like. Clicking a date
   in **Recorded Dates** shows who was present, and lets you edit or delete it.
5. **Print the PDF.** On the record page, press **Print Record (PDF)** to download a landscape A4
   attendance sheet — student names down the side, the recorded dates across the top
   (shown as day/month/two-digit-year, e.g. `13/11/26`), and a tick where each student attended.

Owner accounts also see **Add Admin** and **All Admins** in the top navigation.

## Running it locally

This is a static site — there is nothing to install or compile.

- **Quick look:** open `index.html` in your browser. Note that ES modules and Firebase work best
  when the files are served over `http://` rather than opened directly from disk, so a tiny local
  server is recommended.
- **Recommended (local server):** from the project folder run one of these, then open the shown
  address (for example `http://localhost:8000`):

  ```
  python -m http.server 8000
  ```

  or, if you have Node.js installed:

  ```
  npx serve
  ```

- **Your own Firebase project:** the demo above points at a specific Firebase project. To run your
  own copy, create a Firebase project (enable **Email/Password** sign-in and create a **Firestore**
  database), then paste that project's web config into `js/firebase-config.js`. It looks like this
  (placeholders only — never commit real keys to a public repository):

  ```
  const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT.firebaseapp.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT.appspot.com",
    messagingSenderId: "YOUR_SENDER_ID",
    appId: "YOUR_APP_ID",
  };
  ```

  You will also need to add at least one admin and publish the Firestore security rules.

## Contact

Questions or feedback? Open an issue on this repository.
