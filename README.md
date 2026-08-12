# Medical Intake & Booking Bot — Telegram

**Status:** Live in production · Ukraine

A Telegram bot that takes a patient from first contact to a booked consultation with a completed medical history already in the doctor's hands — no app, no email, no web form.

The patient answers a structured pre-consultation questionnaire in their own language, picks a slot, and gets a reminder the day before. The doctor opens Telegram and reads a finished anamnesis before the patient sits down.

---

## The client

A general surgeon in Odesa running private consultations alongside hospital work. Booking was a paper notebook and a phone; the first ten minutes of every fifteen-minute consultation were spent taking the same verbal history, question by question.

Practice details are not published here by agreement with the client.

---

## Three constraints that shaped everything

**1. The patients are not web users.** Predominantly 45+, reachable on Telegram, effectively not reachable by email. Any flow requiring an email address or a web sign-up would have lost most of them at the first step.

**2. The interface language is fixed by law.** Ukrainian legislation requires patient-facing service in Ukrainian. Every string the patient sees is Ukrainian — this is a compliance requirement, not a preference.

**3. The doctor's technical comfort is zero.** Whatever got built had to be operable by someone who uses a smartphone for calls and nothing else. That ruled out any solution with an admin panel to learn.

### Why not an off-the-shelf scheduler

Cal.com, Calendly and similar tools were evaluated and rejected. All of them require a patient email address, some require a postal address, and all of them hand the patient a web UI in a layout and language the target demographic bounces off. A scheduling system was built inside Airtable instead — fewer moving parts, no third party holding patient contact data, and full control over the conversation.

---

## The flow

```
Patient opens the bot
      │
      ├─ Consent gate — explicit opt-in, refusal path handled
      │
      ├─ Identity        full name · phone · age · sex
      │
      ├─ Chief complaint free text, the patient's own words
      │
      ├─ Localization    region → anatomical quadrant → irradiation
      │
      ├─ Symptoms        accumulating multi-select, with an exit option
      │
      ├─ History         prior surgeries · chronic conditions
      │                  allergies · current medication
      │
      ├─ Labs            what the patient has · what is still needed
      │
      ├─ Booking         available day → time slot
      │
      └─ Complete ──┬─→ patient record written
                    ├─→ slot flipped to occupied and stamped
                    ├─→ doctor notified in Telegram
                    └─→ patient reminded the day before
```

Around twenty conversational steps, keyboard-driven wherever the answer can be enumerated. The patient types only where free text is clinically necessary — the complaint, and the open history fields.

---

## Architecture

Two independent workflows, deliberately separated: one is event-driven and must respond immediately, the other runs on a schedule and must never interfere with a live conversation.

### Intake — event-driven

```
        Telegram Trigger
               │
               ▼
      ┌──────────────────┐
      │   State machine  │  one Code node owns the entire
      │   (Code node)    │  conversation: current step,
      └────────┬─────────┘  next step, reply text, keyboard
               │
        ┌──────┴──────┐
        │             │
   needs slots?   normal reply
        │             │
        ▼             ▼
   read availability  send message
        │
        ▼
   build day / time keyboard
        │
        ▼
   final step ──► write patient record
                 ──► mark slot occupied
                 ──► confirm to patient
                 ──► notify doctor
```

### Reminder — scheduled

```
Daily trigger
      │
      ▼
read tomorrow's occupied slots
      │
      ▼
format per patient
      │
      ▼
send reminder
```

| Layer | Tool |
|---|---|
| Conversation | Telegram Bot API |
| Orchestration | n8n — self-hosted, Docker, own VPS |
| Data & state | Airtable |
| Logic | JavaScript (n8n Code nodes) |
| Infrastructure | Ubuntu · Docker · Nginx · Let's Encrypt |

---

## Data model

Two tables. **Patients** holds the completed intake — identity, complaint, localization and irradiation, associated symptoms, surgical and chronic history, allergies, current medication, lab status, consent flag and request date. **Slots** holds the schedule — date, time, status, and the patient identity stamped on booking.

Slots are pre-generated in bulk by CSV import against the doctor's fixed weekly consultation window, in fifteen-minute increments, a quarter of a year at a time.

The design decision worth naming: **the questionnaire structure is clinical, not generic.** Complaint, then region, then anatomical quadrant, then irradiation — that is how a surgical history is actually taken. A generic form builder would have produced a flat list of fields and a useless document. The value to the doctor is that the record reads like notes he would have written himself.

---

## Engineering notes

The problems that actually cost time, and what solved them.

### n8n's Telegram node cannot render dynamic keyboards

The built-in node accepts a reply keyboard only as a static value. Expressions inside `reply_markup` are not evaluated, so a keyboard computed at runtime — available slots, for instance — silently degrades to nothing. No error, no warning, just a message with no buttons.

Solved by bypassing the node: build the API call inside the Code node and fire it with a plain HTTP request.

```js
const keyboard = JSON.stringify(replyKeyboard);
const url = `https://api.telegram.org/bot${TOKEN}/sendMessage`
  + `?chat_id=${chatId}`
  + `&text=${encodeURIComponent(replyText)}`
  + `&reply_markup=${encodeURIComponent(keyboard)}`
  + `&parse_mode=HTML`;
```

The related trap: keep the keyboard as a plain object in session storage and stringify it once, at URL-construction time. Stringifying early and re-stringifying later produces double-escaped JSON that Telegram accepts without complaint and renders as nothing at all.

### Type coercion in conditional nodes

Comparing a numeric step value inside an IF node routes incorrectly — coercion between the JSON number and the comparison value does not behave as expected, and the built-in type conversion does not reliably fix it.

Solved by not asking the IF node to reason about anything. The Code node returns a dedicated boolean, and the IF node checks that:

```js
return [{ json: { ...payload, needSlots: nextStep === SLOT_SELECTION_STEP } }];
```

This also made a separate bug disappear: conditional nodes were intercepting messages before the reset logic in the Code node could run, so the restart command didn't work. One fix, two problems — which usually means the original design was wrong rather than buggy.

### Workflow state must be written back explicitly

The static-data store returns a reference, but mutations are not persisted unless the key is assigned again:

```js
const sessionKey = `session_${chatId}`;
let session = $getWorkflowStaticData('global')[sessionKey] || { step: 0, data: {} };
// ... mutate session ...
session.step = nextStep;
$getWorkflowStaticData('global')[sessionKey] = session;   // not optional
```

Omit the last line and the conversation silently restarts on every message — a failure mode that looks like a Telegram problem and isn't.

### The loop guard

Every branch must advance to the *following* step, never the current one. The single exception is the symptom multi-select, which loops on itself by design until the patient picks the exit option — and that branch is exactly where the infinite loop first appeared. Deliberate self-reference is the one place a state machine needs a guard rail, because it's the one place the usual rule doesn't apply.

### Database field-type sensitivity

- **Single-select fields reject any value not already in the option list** — including values that differ only by an emoji. Buttons labelled with a trailing emoji wrote fine to long-text fields and failed on single-select. Emojis were removed from button labels and volatile fields converted to long text.
- **Numeric fields** need parsing in code *and* an unquoted expression in the request body. Quoting it sends a string and the write fails.
- **Field names must match exactly**, including Ukrainian orthography. A single mismatched name fails the entire write with a 422 that names only the first offender — so a broken import is fixed one round trip at a time unless you validate the whole set first.

### Credential rotation

Airtable authenticates by bearer token through a header-auth credential. When a token is rotated it must be updated in the credential entry itself, not only where it appears to be referenced. A stale credential returns a 401 that reads like a permissions problem and sends you looking in the wrong place entirely.

---

## Privacy and compliance

Medical data is not ordinary data, and the system was built accordingly.

- **Explicit consent gate.** No clinical question is asked before the patient accepts the data-processing notice. Refusal ends the conversation politely with an alternative route to a human — it does not nag and it does not re-ask.
- **The consent screen states plainly** who sees the data (the treating doctor, and no one else), that it is not shared with third parties, and that it is used for medical purposes only.
- **The bot identifies itself as a bot** and states that it does not diagnose. It gives no medical advice at any point. Its stated job is narrow: hand the doctor a completed history before the consultation.
- **Ukrainian-language patient interface**, per language-of-service legislation.
- **Nothing patient-related is published.** No records, no identifiers, no credentials, no infrastructure detail.

---

## Outcome

| | |
|---|---|
| Verbal history-taking per consultation | ~10 minutes → none |
| Booking, reminders, doctor notification | Fully automated |
| Paper notebook | Retired |
| Ongoing support required from the developer | None |

The doctor was handed a written manual in his own language and has operated the system since without assistance. That last line is the one I'm most pleased with: a system that needs its author present is not finished.

---

## About this repository

This is a **case study, not a source release.**

The running system handles real patient data for a real medical practice. No workflow exports, no source, no schema files, no credentials, and no patient records are published here — nor will they be. What is documented is the architecture, the constraints, the problems that surfaced in production, and the reasoning behind each solution. The code fragments above are illustrative and stripped of context; they demonstrate an approach and do not run anything.

If you're deciding whether I can build something like this for you, this document is the answer.

---

## Author

**Elena Shved** — automation developer
Booking, intake and client-communication systems for service businesses.

[elenish.dev](https://elenish.dev) · [@elenish_dev](https://instagram.com/elenish_dev) · elenish.automation@gmail.com

---

© 2026 Elena Shved. All rights reserved.
Published for portfolio purposes. The described system is proprietary and not licensed for reuse.
