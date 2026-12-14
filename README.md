# YouthQuake camp admin portal (prototype)

A front-end-only mockup of a camp administration portal and participant registration form. All data is fictional and stored in the browser's `localStorage`. There is no backend, authentication, device sync or secure storage — **do not enter real personal information**.

## Running

Serve the project root from a local web server so both pages share the same storage origin and camera scanning works:

```sh
python3 -m http.server 8000
```

- Admin portal: <http://localhost:8000/>
- Registration form: <http://localhost:8000/registration/>

Opening `index.html` directly from disk works for most features, but camera QR scanning requires a secure origin (`localhost` or HTTPS). Bootstrap, Bootstrap Icons, fonts and `html5-qrcode` load from CDNs, so an internet connection is needed.

## Admin portal

Uses a roster of 50 fictional participants (`YQ-001`–`YQ-050`), plus sample mentors, speakers and observers.

| Section | What it does |
| --- | --- |
| Overview | Registered, checked-in and yet-to-arrive participant totals, phones in custody and check-in progress. |
| Check-in desk | Search a person and complete their checklist (registration, shirt, info pack, phone). Participants must have a phone recorded or be marked as having none; mentors and guests don't hand in phones. Follow-up notes and missing shirts are flagged **Needs attention**. No paper signature is required. |
| Participants | Searchable directory with a **Needs attention** filter. Profiles include group assignments and one workshop choice per day (3 days, 3 options each). |
| Mentors & guests | Directory with search and category/status filters. Speakers and observers have a single overall check-in. Mentors can have an optional devotion group and multiple departments. |
| Devotion / Team-building groups | Group rosters with check-in status; assigned mentors appear in devotion groups. |
| Workshops | Rosters by day and **Workshop check-in** by camera QR scan or typed participant ID. The QR must contain only the ID (e.g. `YQ-001`). Scans are rejected if the code is unrecognised, belongs to a mentor/guest, is for a different workshop or is already checked in. Manual check-in and undo are available. Camp check-in is not required. The portal does not generate QR codes. |
| Phone returns | Records collection and return times, with corrections. |
| Finance | Sample payments plus payments submitted via the registration form. Payments can be confirmed, flagged with a follow-up note or reverted. Expense claims (with an optional receipt reference, no file) can be submitted, approved, rejected or reopened. Shows confirmed income, outstanding payments, approved expenses and a demo net (income − approved claims; not a cash balance). |
| Activity log | Local record of check-in, checklist, follow-up, phone and reset actions. Text edits log that a field changed, not its content. Keeps the newest 500 events; no staff identity is recorded, so it is not a real audit trail. |
| Reports | CSV downloads for participants (including workshop choices and check-ins), mentors, guests and phone custody. |

**Reset demo** restores the sample check-in, workshop and finance data. The activity log is kept and a reset event is added.

## Registration form

`registration/index.html` is a responsive participant-registration preview with a fictional payment step (sample account details and a non-scannable QR). Workshop options and capacity percentages are placeholders.

On submit, only the name, payment reference, method, amount and whether a receipt was selected are saved to the admin **Finance** section. Nothing is sent anywhere, receipt files are never stored, and the submission does not add a participant to the check-in roster.

## Theme

Both pages follow the system light/dark setting until the **Dark theme** toggle is used; the choice is remembered and shared between pages (`theme.js`).

## Project structure

```
index.html, app.js, styles.css   Admin portal
finance.js                       Finance section UI
finance-store.js                 Finance data storage and validation (shared with registration)
theme.js                         Light/dark theme handling
registration/                    Registration form
finance-store.test.js            Tests for finance-store.js
```

## Tests

```sh
node --test
```
