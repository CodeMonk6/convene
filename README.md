# Convene

**Find a time *and* lock a room in one flow — with double-booking made physically impossible by the database.**

![Next.js](https://img.shields.io/badge/Next.js-14_App_Router-000000?logo=next.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-Postgres_·_Auth_·_RLS-3ECF8E?logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-EXCLUDE_constraint-4169E1?logo=postgresql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![Resend](https://img.shields.io/badge/Resend-transactional_email-000000?logo=resend&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-tested-6E9F18?logo=vitest&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-deploy-000000?logo=vercel&logoColor=white)

---

## What it does

Scheduling a meeting in most organizations is two disconnected chores: a polling tool (Doodle and friends) to find *when* people can meet, and a separate spreadsheet, room board, or ad-hoc Slack thread to grab *where*. Because the two halves never talk to each other, the same three failures recur:

- A time is agreed before anyone checks rooms — and no qualifying room is actually free for that slot.
- Two organizers grab the same room for overlapping times, because the "ledger" is whatever someone glanced at last.
- After the time and room are settled, an invite gets hand-copied into calendars, and external guests are often missed entirely.

**Convene's thesis:** room availability should be a first-class part of the polling view, and the final booking should be a single atomic database operation that *cannot* double-book. Everything else — calendar delivery, notifications — flows from those two decisions.

The result is one continuous flow: propose candidate times → collect votes → see which rooms qualify for each slot live → finalize a time *and* room together → calendar invites and a confirmation go out automatically.

## How it works

A single Next.js application backed by a single Postgres database. No microservices, no Redis, no external calendar API acting as the source of truth.

```
            ┌──────────────────────────────────────────────────────┐
            │                Next.js (App Router)                    │
            │  RSC pages · server actions · route handlers · UI      │
            └───────────────┬───────────────────────┬───────────────┘
                            │                        │
              signed-in user│ (cookie-bound,         │ anonymous guest
              under RLS      │  per-user)             │ (tokenized link)
                            ▼                        ▼
                 ┌────────────────────────────────────────────┐
                 │        Postgres (Supabase) — the ledger      │
                 │  • RLS on every table                        │
                 │  • EXCLUDE constraint = no overlapping books │
                 │  • finalize() runs as one transaction        │
                 └───────────────────┬──────────────────────────┘
                                     │  on successful commit
                          ┌──────────┴──────────┐
                          ▼                     ▼
                   ✉  Resend (.ics)        💬 Slack webhook
                   RFC 5545 invite         confirmation post
```

- **Polling with a live room overlay.** For each candidate slot, the tally view shows yes / maybe / no counts *and* which rooms qualify right now — a room qualifies if its capacity meets the requirement, its equipment is a superset of what's needed, and it has no confirmed booking overlapping that slot. The view refreshes continuously so a competing booking shows up within seconds.
- **Atomic finalization.** Picking a slot and room inserts one `confirmed` booking inside a single database transaction. If the room was taken a moment earlier, the write is rejected and the organizer cleanly re-picks — no half-finished state.
- **Two front doors, one secure path.** Internal users sign in with a domain-restricted magic link so every vote is attributable. External guests vote through a per-participant token with no account; their input only ever reaches the database through a hardened server route, never directly.
- **Side effects after commit, never inside it.** The booking commits first; the calendar email and Slack post happen afterward with retry. A flaky notification can never roll back a confirmed booking.

## Highlights

- **Double-booking is structurally impossible, not just unlikely.** A Postgres `EXCLUDE USING gist` constraint over `(room, time range)` for confirmed bookings makes two overlapping reservations a constraint violation at the storage layer. There is deliberately *no* read-then-write availability check in application code — the only authoritative guard is the database itself, so no race condition can slip through.
- **A concurrency test that guards the one invariant.** An automated test opens two independent database connections and races them to insert overlapping confirmed bookings; exactly one must fail with the exclusion-violation error code. This is the heart of the test suite — if the guarantee ever regresses, the build goes red.
- **Idempotent finalize.** The finalize endpoint accepts an idempotency key; replays return the cached result instead of creating a second booking, so retries and double-clicks are safe.
- **Timezone discipline.** Every timestamp is stored as UTC (`timestamptz`); the organizer's IANA zone is kept only for display. Participants always see slots in their own local time, with no fixed offsets ever persisted.
- **Real calendar files, not a brittle API integration.** Convene emits standards-compliant RFC 5545 calendar invites with a stable UID and a sequence number that increments on re-finalize, so calendar clients update the existing event instead of spawning duplicates. Invites open cleanly in Apple Calendar, Google Calendar, and Outlook.
- **Security by construction.** Row-Level Security on every table; the privileged service-role key is confined to server-only modules by a lint guard; anonymous voting tokens are stored hashed, never in plaintext.

## Tech stack

| Layer | Choice |
| --- | --- |
| Framework | Next.js 14 (App Router), React 18, TypeScript (strict) |
| Data + Auth | Supabase — Postgres, magic-link Auth, Row-Level Security |
| Integrity | Postgres `EXCLUDE USING gist` constraint + transactional finalize function |
| Email | Resend (RFC 5545 `.ics` delivery) |
| Notifications | Slack incoming webhook |
| UI | Tailwind CSS + shadcn/ui (Radix primitives) |
| Validation | Zod |
| Testing | Vitest (concurrency / exclusion regression test) |
| Deploy | Vercel |

## Status

Phase 1 is a complete end-to-end vertical slice: create a meeting → invite internal and external participants → collect votes → review the live tally with the room overlay → finalize a time and room atomically → deliver calendar invites and a Slack confirmation. The schema is intentionally designed to grow into later phases — reminders, recurrence, and richer rescheduling — without a rewrite. Source is maintained in a separate private repository.
