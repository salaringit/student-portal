# Student Portal

A school management platform I built and maintain — student records, staff and payroll, tuition accounting, NFC attendance terminals, a campus wallet, an internal messenger, a parent portal, online classes and a periodic evaluation system. **123,004 lines of Python across 25 Django apps**, 27,335 of them tests, running in production.

**The source is private.** This repository is the write-up. If you're evaluating my work and want to read the code, ask me and I'll give you access.

---

## What it handles

**Student records** — enrolment, guardians, classes and sections, grades, attendance history, health and disciplinary records, and per-student reporting. Term exam schedules, in-person homework graded from the class roster, and school trips with signup. The largest app in the project (27k lines).

**Parent portal** — parents have their own accounts, identity checks and a messaging scope limited to their own children. For each child they see homework and exams, the weekly schedule, attendance, online-class presence, health notes, finances, counselling notes and teacher reports, and can book meetings with staff.

**Staff and payroll** — staff directory with permission levels, task threads, leave policy and overtime, onboarding, holidays, daily work approval, a secretariat for letters with an edit trail, and payroll with rule-based deductions applied by a scheduled command.

**Tuition and accounting** — fee schedules per academic year, payments, discounts, cheque tracking and handover, debtor reports, refunds, expense budgets and an asset register with depreciation. A collections workflow with dunning rules and recorded promises to pay, online payment through a gateway, and an audit log of financial changes. Reporting is exportable to Excel.

**Campus wallet** — a stored-value card ledger with top-up requests, receipt approval and online top-up. Balances are never stored: every report and balance is derived from the transaction ledger.

**NFC attendance** — physical card terminals at the entrances push scans to the portal. The same card backs a buffet wallet, so a student taps once to be marked present and again to pay for lunch.

**Messaging** — a WebSocket messenger over Django Channels: private chats, groups, broadcast channels, replies, reactions, polls, read receipts, voice notes, scheduled messages and call rooms. I extracted a standalone, fully public version of this app — [**django-realtime-chat**](https://github.com/salaringit/django-realtime-chat) — if you want to read real code from this project.

**Online classes** — integration with an external video service. Entry rules differ by role: a student can only join their own open class, a teacher only from shortly before their period. Attendance is computed from join and leave intervals, with lateness and low-attendance warnings and a view for parents.

**Evaluation and management metrics** — a periodic multi-rater evaluation system (`weather`) with weighted scoring, turnout tracking that preserves anonymity, and individual reports at three privacy levels. A companion app (`observatory`) watches the resulting metrics against thresholds, raises alerts and issues, explains its priorities, and runs the evaluation cycle on a schedule.

**Teacher panel** — daily work reports, counselling referrals, weekly feedback, class records with photos and video, and an office section for leave, overtime and letters, so teachers don't have to use the administrative panel.

**Welfare and library** — loan requests, camps and events with online, card or receipt payment, and partner discount codes with a public verification page. A family library with lending and ownership transfer between families.

**Smaller modules** — a graduate registry with a self-service panel, an honours and achievements module with a review workflow, a video showcase, targeted pop-ups, web push broadcasts, short links, a games hub (chess with leagues, sudoku, word and arcade games) and a calendar/identity layer that a separate calendar service reads from.

**Pre-registration** — the public enrolment funnel. Parents apply, verify by SMS, and the application lands in the staff review queue.

---

## How it is put together

```
Browser ──HTTP──────►  middleware chain  ──►  app views  ──►  services  ──►  models
   │                        │
   │                        ├── authentication gate   (allowlist of public paths)
   │                        ├── request filtering
   │                        ├── role authorisation
   │                        └── visit and activity tracking
   │
   └──WebSocket──►  Channels consumers  ──►  Redis channel layer
```

Authentication is enforced once in the middleware chain against an allowlist of public paths, rather than repeated on every view. Activity and page visits are recorded as requests pass through, which is what the usage reporting is built on. Live traffic runs on a separate ASGI path so it never touches the request/response cycle.

| | |
|---|---|
| Framework | Django 5.2 |
| Realtime | Django Channels, `channels_redis` |
| Users | Custom model keyed on phone number, with a role record |
| Calendar | `django-jalali` — the school year is Solar Hijri throughout |
| Notifications | Web Push (VAPID) and SMS |
| Reporting | Server-rendered pages plus Excel and PDF export |
| Sign-on | Signed tokens shared across the portal's subdomains |

---

## Things I'd point to in a review

**The academic year is resolved per request, not assumed.** Financial and academic records are scoped to a school year, and staff routinely look at a previous one. Deriving the year from `now()` would have quietly corrupted historical reporting the moment someone opened last year's books.

**Business rules live in services, not in views.** Create and edit forms both go through the same service function, so one of them cannot slip past a rule the other enforces. This pattern runs through the newer apps.

**Reports come from the ledger, never from a stored balance.** The wallet and finance reports are computed from transaction rows, so a report and a balance cannot silently disagree — and if they ever did, that is itself a report.

**Ownership transfer is transactional.** In the library, gifting or handing over a copy locks the row, so two simultaneous requests on one copy cannot both succeed.

**Anonymity is preserved where it matters.** The evaluation system tracks who has responded without recording what they said, and free-text answers are summarised from anonymised copies rather than the originals.

**Attendance is a write-only ingestion path.** Terminals are unattended hardware on the local network. They authenticate as devices, not as users, and can only push — a compromised reader cannot read student data back out.

**Class attendance counts time, not devices.** Presence is the union of join intervals, so a student connected from two devices is not counted twice.

**A parent's view never trusts an ID from the URL.** Every parent-facing view resolves the child through one function that checks ownership, so changing a number in the address bar cannot reach someone else's child — and parents only ever see the current school year.

**Lookups that could become an enumeration oracle are closed.** In the video-sharing feature, finding a recipient by national code is limited to staff; otherwise the portal turns into a directory a student could probe with guessed codes.

**Per-user state lives on the membership row.** In the messenger, pin, archive and mute belong to `ChatMember` rather than `Chat`, so two people can hold entirely different views of the same conversation.

**Payroll deductions run as a scheduled command, not on request.** Nobody's salary depends on someone happening to load a page.

**Scheduled automation is safe to repeat.** Each step of the evaluation cycle is idempotent — a stage that already created its period doesn't create another — so a retried or doubled run does nothing the second time.

---

## Why the source isn't public

It runs in production and holds records for real students, including minors, and moves real money. Publishing the authentication flow, the request-filtering thresholds, the device authentication scheme or the money-writing handlers would hand an attacker a map of a live system. Even a redacted mirror is shared selectively rather than posted openly.

The private repository is a redacted mirror of release `v1.32.0` — credentials removed, client identity removed, and 62 security-sensitive components replaced by documented placeholders. Tests that exercise those components are left out too.

---

## Want to see the code?

- **[django-realtime-chat](https://github.com/salaringit/django-realtime-chat)** — the messenger, extracted and fully public
- **[django-shop-api](https://github.com/salaringit/django-shop-api)** — a DRF e-commerce backend, fully public

For the portal itself, email me at [personal.salarmir@gmail.com](mailto:personal.salarmir@gmail.com) and I'll add you to the private repository or walk you through it.

<sub>Published with the client's permission. Company name, domain and credentials are not included anywhere in this repository or the private one.</sub>
