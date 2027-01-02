<p align="center">
  <img src="assets/icon.png" width="96" alt="YaraTel icon">
</p>

<h1 align="center">YaraTel</h1>

<p align="center">
  <b>The appointment calendar that answers the phone.</b><br>
  A telephone assistant that books, moves and cancels appointments, a live calendar for the team, and a page of their own for customers. For practices and every other business in Germany that works by appointment.
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img alt="Speech recognition" src="https://img.shields.io/badge/ASR-Parakeet%20via%20sherpa--onnx-6E40C9">
  <img alt="Languages" src="https://img.shields.io/badge/languages-7-0E7C86">
  <img alt="Tests" src="https://img.shields.io/badge/tests-3%2C280%20passing-2EA44F">
  <img alt="Source" src="https://img.shields.io/badge/source-proprietary-lightgrey">
</p>

> **About this repository.** YaraTel is a commercial product by YaraMed. The source code is
> proprietary and kept in a private repository. This page describes what the system does and how it
> is engineered. [Kurzfassung auf Deutsch](#yaratel-auf-deutsch)

![A call beside the calendar: the time is reserved while the caller decides](assets/call-reserved.png)
<sub>A call and the calendar side by side, from the demo film. The patient has asked for a check-up on Tuesday at ten. The assistant reads the appointment back, and the time is already reserved in the calendar while the patient decides. The call was typed in the dashboard's test call; the practice and all names are invented. The line under the picture is the English translation.</sub>

## What it does

A caller says what they need. YaraTel turns the call into:

- a **booked appointment**, in the times the business has opened, after the caller's clear yes
- a **moved or cancelled appointment**, if the call comes from the number on file
- an **offer to the waiting list** when a time becomes free
- a **task for the team** for everything a person must handle: a callback, a prescription, a quote
- a **record of the call** as text, with its result and a one-line summary. No sound is stored.

Every change is on the team's screens and on the customer's own page at once.

## How it works

One call, step by step:

1. **The greeting.** The business's own text. Every caller hears that they are speaking with a digital
   assistant.
2. **The request.** In German the caller speaks freely. In English, French, Spanish, Arabic, Persian
   and Turkish a menu answered with the keypad leads through the call.
3. **Who is calling.** A practice asks for the date of birth and the name, every other business for
   the telephone number and the name.
4. **The business's own questions**, in its own words, if it has set any for this service.
5. **A free time**, taken from the calendar. While the caller decides, it is reserved for them: nobody
   else can take it, on the phone, online or at the desk.
6. **The read-back.** Day, date, time and person are said once more. Only a plain yes books.
7. **Afterwards.** The appointment stands in the calendar, the customer gets a confirmation, and
   what the assistant could not settle is a task for the team.

<table>
  <tr>
    <td width="50%" valign="top"><img src="assets/call-booked.png" alt="Booked after the caller's yes"></td>
    <td width="50%" valign="top"><img src="assets/call-patient.png" alt="The patient's text message and page"></td>
  </tr>
  <tr>
    <td valign="top"><sub><b>Booked.</b> After the yes, the appointment stands in the calendar without reloading.</sub></td>
    <td valign="top"><sub><b>The patient's side.</b> A message with a link to a page of their own.</sub></td>
  </tr>
  <tr>
    <td valign="top"><img src="assets/call-moved.png" alt="Second call: the appointment is moved"></td>
    <td valign="top"><img src="assets/call-offered.png" alt="Third call: cancelled, and offered to the waiting list"></td>
  </tr>
  <tr>
    <td valign="top"><sub><b>Second call: moved.</b> From Tuesday to Thursday. The old time is free for the next caller.</sub></td>
    <td valign="top"><sub><b>Third call: cancelled, and offered on.</b> The next patient on the waiting list gets the offer, and the time is held until they answer.</sub></td>
  </tr>
</table>

The team works in the dashboard:

| Screen | What happens there |
|:---|:---|
| **Kalender** | The live calendar by day or week, for one person or the whole team. |
| **Aufgaben** | What a person has to handle, each with a link to its call. |
| **Anrufe** | Every call with its text, result and summary. |
| **Auswertung** | The week's calls in figures, reviewed by the team. |
| **Patienten** or **Kunden** | The people on file, with their appointments. |
| **Warteliste** | Running offers, who is waiting, and the figures of the last 30 days. |
| **Assistent** | Exactly the times a caller would be offered, and a switch to pause the assistant. |
| **Testanruf** | A call without a telephone: type or speak what a caller would say and watch the calendar change. |
| **Einrichtung** | The set-up guide, from the services to the first test call. |

![The calendar of the whole team](assets/calendar.png)
<sub>The week of a demo practice with two doctors. Colours show the kind of appointment.</sub>

## What's new

**January 2027**

- **The telephone line has its own ear and voice.** It hears with our own speech
  model and can speak with recordings alone. [More](#the-telephone-line)
- **Said back and corrected.** A date of birth or a telephone number heard for the first time is said
  back before it is stored, and a no can carry the correction. [More](#nothing-is-booked-by-accident)
- **Better at understanding requests.** On 159 sentences it had never seen, the assistant now
  recognises 83 % of the requests, before 54 %. [More](#measured-not-guessed)
- **Lernassistent (learning assistant).** It notices what a team corrects again and again and offers
  it as a suggestion. [More](#lernassistent-it-counts-and-suggests)
- **A Setup for Windows** installs YaraTel on a business's own computer, for the calendar, the
  dashboard and the test call.

**December 2026**

- **Yara-Diktat.** Speak instead of type in the dashboard's text fields, with our own recogniser.
- **WhatsApp for the team.** Changes, a morning overview and urgent tasks on the team's phones,
  without a patient's name.
- **"Problem melden" (report a problem).** An encrypted report that only YaraMed can open.
  [More](#security-and-privacy-by-design)

## At a glance

| | |
|---:|:---|
| **\~39,000** | lines of application Python, plus \~15,500 lines of frontend |
| **3,280** | automated tests, all passing (\~26,300 lines) |
| **23** | scripted checks that work the real pages in a browser |
| **7** | languages on the phone and on the customer's page, two of them written right to left |
| **1,457** | recorded sentences, dates and times, so that a call does not depend on a live voice |
| **7** | templates: three kinds of practice, electrician, hairdresser, and two open ones |

## Engineering highlights

### Nothing is booked by accident
Whatever leads the conversation cannot book. It can only reserve a time, and the reservation expires
by itself. Booking, moving and cancelling happen in fixed program code, after the read-back and a
plain yes. An unclear answer is never taken as a yes: the read-back is said again, and the keys 1 and
2 are offered for yes and no. A "ja" spoken into the middle of a read-back books nothing.

The same care applies to what a caller says about themselves. A new caller's date of birth and
telephone number are said back before anything is written. *"Nein, neunzehnhundertachtzig"* is
understood as the correction.

### No double booking, by the database itself
Two people can want the same time in the same second: one on the phone, one online, one at the desk.
An exclusion constraint in PostgreSQL refuses the second overlapping appointment, whatever the
application above it believes. The caller hears that the time has just gone, and the next free ones.

### A screen changes if and only if the calendar did
Every change writes its event in the same transaction. PostgreSQL announces it when the transaction
commits, and every open screen follows. A change that fails is never shown, and one that succeeded is
never missed by a screen that was offline: it catches up when it comes back. The same events are the
history of each appointment: reserved, booked, moved, when and by whom.

### Understanding without a language model
German callers speak freely, and the sentence is read by rules: requests, dates (*"nächste Woche
Donnerstag um elf"*), numbers, names compared by sound, yes and no. The rules are fast, run anywhere,
cost nothing per call and give the same answer every time. Every fact a caller hears comes from the
database, in fixed wording.

A mode led by a language model is an option, under the same rule: it can reserve, and it has no
function that books.

### Emergencies come first
Every sentence is checked for emergency words before anything else looks at it, in every language that
is switched on. In a practice they lead to the fixed emergency text with 112 and an urgent task for
the team. In other businesses fire, gas and electric shock count as an emergency. YaraTel gives no
medical advice and does not judge urgency.

### Measured, not guessed
Each step in understanding is measured on sentences fixed beforehand, and the last count uses
sentences nobody has tuned on.

A search by meaning, with a small embedding model, looked like the modern answer. It was measured
before it was built. Better word lists in the rules understood more than the search did, without a
model and without extra memory, so the search was not built:

| 159 fresh German sentences | Before | Now |
|:---|---:|---:|
| Requests understood, of 120 | 65 (54 %) | **99 (83 %)** |
| Left open, the assistant asks again | 42 | **17** |
| Taken for another request | 13 | **4** |
| No request, but taken for one, of 39 | 2 | **1** |

<sub>The sentences were written by language models, not spoken by callers.</sub>

Our speech recogniser was measured the same way, with synthetic voices at the sound of a telephone. A
date of birth came through right in 148 of 160 answers and wrong in 3. That is why it is said back, and why the
keys are offered wherever a short answer gets lost on the line.

### The telephone line
The rules of a call are kept apart from the telephone technology: which sentences cannot be
interrupted, how long a silence may last, what a key means, what happens when a transfer fails. The
part that touches the telephone system decides nothing and can be exchanged.

- **Two roads in every call.** If speech is not understood, the call goes on with the keypad. A call
  that cannot go on becomes a task for the team.
- **The assistant waits.** After a question for a name, a date or a number it gives the caller
  2.5 seconds of silence before it takes the answer as finished.
- **A voice without a live service.** The fixed sentences and the German dates and times are
  recordings. What a business named itself is recorded once.

### The waiting list fills the gap
A freed time is offered to the people it suits, by priority and then by waiting time, and it is
reserved for them while they decide. With days to spare one person is asked at a time; shortly before,
up to three at once, and the first yes takes it. Moving someone forward frees their old time, which is
offered on. The team sees who was asked and why.

### A page of their own, without a password
"Meine Termine" opens from a link or a QR code. Customers sign in with their mobile number and a code,
see their appointments, move or cancel them, and book online if the business allows it. The page is in
all seven languages.

<p align="center">
  <img src="assets/patient-page.png" width="720" alt="The customer's page on a phone, after booking, moving and cancelling">
</p>
<p align="center"><sub><b>"Meine Termine" after each of the three calls:</b> booked for Tuesday, moved to Thursday, cancelled.</sub></p>

### Every business, its own words
A practice and an electrician ask their callers different things. A business chooses a template with
services, questions and requests, and changes what it likes. A template never invents a fact: no
price, no opening hour, no person. A practice reads *Patient*, other businesses *Kunde*. For work at
the customer's address the assistant asks for the address and books only inside the service area.

### Lernassistent: it counts and suggests
No language model and no training: the Lernassistent counts what a team does.

- **Words.** A word corrected the same way in three dictations is offered in the fourth.
- **Names.** The same for a name the assistant wrote down wrongly.
- **Settings.** If a kind of appointment is really booked longer or shorter than set, or callers keep
  using a word the assistant does not know, it proposes the change. The dialog opens filled in, and a
  person saves it.

Nothing is applied by itself unless someone switches a replacement to "always", and that can be undone
with one click. Only the two spellings are kept, never the sentence or the customer.

### Security and privacy by design
- each business's data is separated by row-level security inside the database, beneath the application
- Argon2id password hashing and a second factor (TOTP) for the team
- no sound of a call is stored; its text is deleted after a period the business sets (30 days to begin with)
- a message names the business, the date and the time, never the kind of appointment or the person
- a customer's copy of their data, its erasure, and exports of appointments, customers and calendar are built in
- an audit log the business can read, which the application can add to but not change
- the operator sees figures, never a customer. Support access is read-only, limited in time, needs a
  reason, and the business sees it and can end it
- a problem report is encrypted to YaraMed's public key (X25519 + AES-GCM)

## Architecture

```mermaid
flowchart TB
    subgraph IN["A call"]
        PHONE["Telephone line<br/>speech and keys"]
        TEST["Test call<br/>typed or spoken"]
    end

    PAGE["Customer's page<br/>Meine Termine"]
    DESK["Dashboard<br/>the team"]

    EAR["Speech recognition, our own<br/>Parakeet via sherpa-onnx"]
    KEYS["Keypad"]

    subgraph CALL["Conversation engine"]
        EMERG["Emergency check<br/>before anything else"]
        RULES["German: rules for free speech"]
        MENU["All languages: guided menu"]
        BACK{{"Read-back<br/>only a plain yes goes on"}}
        EMERG --> RULES --> BACK
        EMERG --> MENU --> BACK
    end

    OUT["Voice: recordings, live voice for the rest<br/>Tasks for the team"]
    CORE["Scheduling core, one write path<br/>reserve · book · move · cancel"]
    DB[("PostgreSQL<br/>no overlap · row-level security<br/>change events")]
    WAIT["Waiting list and reminders"]
    MSG["Messages<br/>SMS · e-mail · WhatsApp for the team"]

    PHONE --> EAR
    PHONE --> KEYS
    TEST --> EAR
    TEST -->|typed| EMERG
    EAR --> EMERG
    KEYS --> MENU
    CALL --> OUT
    RULES -->|"reserve"| CORE
    MENU -->|"reserve"| CORE
    BACK -->|"yes"| CORE
    PAGE <-->|"book, move, cancel · live view"| CORE
    DESK <-->|"every change · live view"| CORE
    CORE --> DB
    DB --> WAIT
    WAIT -->|"reserve and offer"| CORE
    DB --> MSG
```

## Tech stack

| Area | Technologies |
|---|---|
| Backend | Python 3.14, FastAPI, Uvicorn |
| Data | PostgreSQL with exclusion constraints, row-level security and LISTEN/NOTIFY; SQLAlchemy (async), asyncpg, Alembic |
| Live updates | Server-sent events, fed by committed transactions only |
| Speech recognition | sherpa-onnx with a German fine-tune of NVIDIA Parakeet-TDT 0.6B (CC BY 4.0), on the CPU |
| Voice | Recorded sentences, and a live voice (ElevenLabs) for what has no recording |
| Telephone | LiveKit Agents behind an exchangeable adapter |
| Understanding | Rules, word lists and phonetic name matching; seven language packs |
| Frontend | HTML, CSS and vanilla JavaScript; no build step |
| Security | Argon2id, TOTP (PyOTP), X25519 + AES-GCM for problem reports |
| Packaging | An installer for an Ubuntu server, Inno Setup for Windows |
| Quality | pytest against a real PostgreSQL, browser checks in Chrome, measuring tools for understanding and speech |

## Screenshots

<table>
  <tr>
    <td width="50%" valign="top"><img src="assets/test-call.png" alt="The test call"></td>
    <td width="50%" valign="top"><img src="assets/calls.png" alt="The list of calls"></td>
  </tr>
  <tr>
    <td valign="top"><sub><b>Test call.</b> A patient asks for a prescription. On the right, what the assistant knows at this moment.</sub></td>
    <td valign="top"><sub><b>Calls.</b> The result of each call and a summary in one line. Test calls are listed and not counted.</sub></td>
  </tr>
  <tr>
    <td valign="top"><img src="assets/call-record.png" alt="The record of a call"></td>
    <td valign="top"><img src="assets/history.png" alt="An appointment with its history"></td>
  </tr>
  <tr>
    <td valign="top"><sub><b>A call's record.</b> What was said, the result, and the team's verdict for the weekly review.</sub></td>
    <td valign="top"><sub><b>An appointment's history.</b> Reserved, booked, moved: when, and by whom.</sub></td>
  </tr>
  <tr>
    <td valign="top"><img src="assets/waiting-list.png" alt="The waiting list"></td>
    <td valign="top"><img src="assets/assistant.png" alt="The times the assistant can offer"></td>
  </tr>
  <tr>
    <td valign="top"><sub><b>Waiting list.</b> A running offer, who is waiting, and the figures of the last 30 days.</sub></td>
    <td valign="top"><sub><b>What does the assistant see?</b> Exactly the times a caller can be offered, for any service and week.</sub></td>
  </tr>
  <tr>
    <td valign="top"><img src="assets/set-up.png" alt="The set-up guide"></td>
    <td valign="top"><img src="assets/services.png" alt="The kinds of appointment"></td>
  </tr>
  <tr>
    <td valign="top"><sub><b>Set-up guide.</b> Nine steps, from the services to a test call. Here: the questions the assistant asks.</sub></td>
    <td valign="top"><sub><b>Kinds of appointment.</b> How long each takes, and whether it can be booked by phone, online and by new patients.</sub></td>
  </tr>
  <tr>
    <td valign="top"><img src="assets/online-booking.png" alt="The settings of the customer's page"></td>
    <td valign="top"><img src="assets/tasks.png" alt="A task for the team"></td>
  </tr>
  <tr>
    <td valign="top"><sub><b>The customer's page.</b> A link and a QR code for the website or the front desk.</sub></td>
    <td valign="top"><sub><b>Tasks.</b> The prescription from the test call, with the caller and a link to the call.</sub></td>
  </tr>
</table>

All screenshots show a demo practice with invented people and telephone numbers. The user interface is
in German, the language of its users.

---

## YaraTel auf Deutsch

**Der Terminkalender, der ans Telefon geht.**

YaraTel ist für Praxen und alle anderen Betriebe, die mit Terminen arbeiten. Der Telefonassistent
bucht, verschiebt und storniert Termine in den Zeiten, die der Betrieb freigegeben hat. Jede Änderung
steht sofort im Kalender des Teams und auf der Terminseite der Kundin oder des Kunden.

- **Nichts wird aus Versehen gebucht.** Der Assistent liest den Termin vor, erst ein klares „Ja“
  bucht ihn. Doppelbuchungen schließt die Datenbank selbst aus.
- **Sieben Sprachen.** Auf Deutsch spricht man frei. Auf Englisch, Französisch, Spanisch, Arabisch,
  Persisch und Türkisch führt ein Menü mit Tasten durch das Gespräch.
- **Notfälle zuerst.** Warnwörter führen zum festen Notfalltext und zu einer eiligen Aufgabe für das
  Team.
- **Nichts geht verloren.** Jeder Anruf steht als Text im Dashboard. Was ein Mensch erledigen muss,
  wird eine Aufgabe.
- **Eine Warteliste**, die frei gewordene Termine von selbst anbietet.
- **„Meine Termine“:** eine Seite für Kundinnen und Kunden, ohne Passwort und ohne App.
- **Datenschutz.** Kein Ton wird gespeichert, Aufbewahrungsfristen legt der Betrieb fest, und eine
  Nachricht nennt nie die Art des Termins.

## About

<img src="assets/yaramed-logo.png" width="240" alt="YaraMed">

YaraTel is designed and built by **Dr. Hamed Hosseinpour** at **YaraMed**
([yaramed.de](https://yaramed.de)), which also makes
[YaraDent](https://github.com/hosseinpourham-cpu/YaraDent), the dictation and documentation software
for medical and dental practices. For a live demo or a walkthrough, please get in touch:

<p>
  <a href="https://www.linkedin.com/in/dr-hamed-hosseinpour-898802374/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Dr.%20Hamed%20Hosseinpour-0A66C2?logo=linkedin&logoColor=white"></a>
  <a href="mailto:yaramed.software@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-yaramed.software%40gmail.com-EA4335?logo=gmail&logoColor=white"></a>
</p>

<sub>© 2026–2027 YaraMed. All rights reserved. This repository contains no source code. Text and images may not be reused without permission.</sub>
