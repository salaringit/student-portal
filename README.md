# Student Portal

A school management platform I built and maintain — student records, staff workflows, tuition accounting, NFC attendance terminals, and an internal messenger. Around 26,000 lines of Python across eleven Django apps, running in production.

**The source is private.** This repository is the write-up. If you're evaluating my work and want to read the code, ask me and I'll give you access.

---

## What it handles

**Student records** — enrolment, guardians, classes and sections, grades, attendance history, health and disciplinary records, and per-student reporting. The largest app in the project.

**Staff and payroll** — staff directory with permission levels, task assignment, leave requests, daily work approval, and payroll with rule-based deductions applied by a scheduled command.

**Tuition and accounting** — fee schedules per academic year, payments, discounts, cheque tracking, debtor reports, refunds, expense budgets and an asset register with depreciation. Reporting is exportable to Excel.

**NFC attendance** — physical card terminals at the entrances push scans to the portal. The same card backs a buffet wallet, so a student taps once to be marked present and again to pay for lunch.

**Messaging** — a WebSocket messenger over Django Channels: private chats, groups, broadcast channels, replies, reactions, polls, read receipts, voice notes and scheduled messages. I extracted a standalone, fully public version of this app — [**django-realtime-chat**](https://github.com/salaringit/django-realtime-chat) — if you want to read real code from this project.

**Pre-registration** — the public enrolment funnel. Parents apply, verify by SMS, and the application lands in the staff review queue.

---

## How it is put together

```
Browser ──HTTP──────►  middleware chain  ──►  app views  ──►  models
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
| Reporting | Server-rendered pages plus Excel export |

---

## Things I'd point to in a review

**The academic year is resolved per request, not assumed.** Financial and academic records are scoped to a school year, and staff routinely look at a previous one. Deriving the year from `now()` would have quietly corrupted historical reporting the moment someone opened last year's books.

**Attendance is a write-only ingestion path.** Terminals are unattended hardware on the local network. They authenticate as devices, not as users, and can only push — a compromised reader cannot read student data back out.

**Per-user state lives on the membership row.** In the messenger, pin, archive and mute belong to `ChatMember` rather than `Chat`, so two people can hold entirely different views of the same conversation.

**Payroll deductions run as a scheduled command, not on request.** Nobody's salary depends on someone happening to load a page.

---

## Why the source isn't public

It runs in production and holds records for real students, including minors, and moves real money. Publishing the authentication flow, the request-filtering thresholds, the device authentication scheme or the money-writing handlers would hand an attacker a map of a live system. Even a redacted mirror is shared selectively rather than posted openly.

The private repository is a redacted mirror — credentials removed, client identity removed, security-sensitive components replaced by documented placeholders.

---

## Want to see the code?

- **[django-realtime-chat](https://github.com/salaringit/django-realtime-chat)** — the messenger, extracted and fully public
- **[django-shop-api](https://github.com/salaringit/django-shop-api)** — a DRF e-commerce backend, fully public

For the portal itself, email me at [personal.salarmir@gmail.com](mailto:personal.salarmir@gmail.com) and I'll add you to the private repository or walk you through it.

<sub>Published with the client's permission. Company name, domain and credentials are not included anywhere in this repository or the private one.</sub>
