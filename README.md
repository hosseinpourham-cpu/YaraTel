# YaraTel

**An appointment calendar with an AI assistant that answers your business's phone.**

YaraTel is for businesses that work by appointment: medical practices,
tradespeople such as electricians, hairdressers, and others. A caller talks
to the assistant, and the assistant books, moves or cancels an appointment
in the times the business has opened in its calendar. The change appears at
once on the team's screen and on the customer's own appointment page.

YaraTel is a product of YaraMed and is being built for businesses in Germany.

[Auf Deutsch lesen](#yaratel-auf-deutsch)

> **Status: in development.** The calendar, the dashboard, the customer page
> and the assistant's conversations run and are tested with invented data.
> The telephone line has not taken a real call yet, and no business uses
> YaraTel yet. A first pilot is being prepared. This page describes what is
> built and says where something is still ahead.

This repository holds information about YaraTel only. The source code is
not public.

## What a caller gets

- **A conversation.** The assistant listens, asks what
  the business wants to know before a booking, and offers free times.
- **Seven languages.** German, English, French, Spanish, Arabic, Persian
  and Turkish. The caller chooses the language by speaking it. A business
  switches each language on for itself.
- **Nothing is booked by accident.** The assistant reads the appointment
  back, and only the caller's clear "yes" books it.
- **Emergencies are not treated as bookings.** Words that signal an
  emergency (medical ones in a practice; fire, gas or an electric shock in
  other businesses) lead to a fixed emergency text.

## What the business gets

- **A live calendar** in the browser. Every change, whoever makes it, shows
  on every open screen at once. Two bookings for the same time are
  impossible.
- **A record of every call** with its transcript, and a list of **tasks**
  for what a person has to handle: a callback, a request the assistant took
  for the team.
- **Its own questions.** The business decides what the assistant asks
  before it books, in the business's own words.
- **Work at the customer's address.** For a service done on site, the
  assistant asks for the address and books only inside the business's
  service area.
- **A waiting list.** When an appointment becomes free, it is offered to
  the customers waiting for one, and the time is held while they decide.
- **A set-up guide** that leads the owner through services, opening times
  and questions, and ends in a **test call**: you type what a caller would
  say and watch the calendar change.
- **Moving in.** The old appointment book can be imported from a CSV or a
  calendar file, with a trial run first and a way back.
- **Templates per kind of business.** Three for medical practices, one for
  electricians, one for hairdressers, and an open one for every other
  business. A template proposes services and questions; the owner decides.

## What the customer gets

- **"Meine Termine"**: a page without a password and without an app. The
  customer signs in with a mobile number and a code, sees their
  appointments, and can move or cancel them. A business can also switch on
  online booking. The page is in the same seven languages.
- **Messages**: a confirmation by SMS with a link, or by e-mail with a
  calendar entry, in the customer's language, and a reminder two days
  before the appointment with a link to cancel. A message never says what
  kind of appointment it is or who it is with.

## How the assistant is kept reliable

- **It cannot book by itself.** It can only hold a time. The appointment is
  read back to the caller, and the caller's yes books it.
- **Facts are not left to an AI model.** Dates, times, the read-back and
  the emergency text are spoken from fixed, tested wording in each
  language. The model never translates or invents them.
- **Three ways to hold a call.** An AI language model (Claude, by
  Anthropic), a rule-based mode for German, and a guided menu answered with
  the keypad. If the model is slow or unavailable, the call continues in
  one of the other two and the caller hears no error.

## The business's data

- Each business's data is separated from every other business's inside the
  database itself, not only in the application.
- Each business sets how long its data is kept. A customer's copy of their
  data and its erasure are built in, as are exports of appointments,
  customers and the calendar.
- Every change is written to a log the business can read.
- The operator sees numbers about a business, never a customer. Support
  access to a business is read-only, limited in time, needs a reason, and
  is visible to the business, which can end it.

## What is still ahead

- A real telephone number with speech in and speech out, and the first
  real calls.
- The first pilot with a business.
- Sending real SMS and e-mail (built, not yet switched on).
- A read-through of the six languages other than German by native
  speakers.
- A lawyer's review of the data-protection documents.
- Running on a production server.

---

## YaraTel auf Deutsch

**Der Terminkalender mit einem KI-Assistenten, der das Telefon Ihres
Betriebs annimmt.**

YaraTel ist für Betriebe, die mit Terminen arbeiten: Arztpraxen,
Handwerksbetriebe wie Elektriker, Friseursalons und andere. Wer anruft,
spricht mit dem Assistenten. Der Assistent bucht, verschiebt oder storniert
einen Termin in den Zeiten, die der Betrieb in seinem Kalender freigegeben
hat. Die Änderung erscheint sofort auf dem Bildschirm des Teams und auf der
Terminseite der Kundin oder des Kunden.

> **Stand: in Entwicklung.** Kalender, Dashboard, Kundenseite und die
> Gespräche des Assistenten laufen und sind mit erfundenen Daten getestet.
> Die Telefonleitung hat noch keinen echten Anruf angenommen, und noch kein
> Betrieb nutzt YaraTel. Ein erster Pilot wird vorbereitet.

**Für Anrufende**

- Ein Gespräch in sieben Sprachen: Deutsch, Englisch, Französisch,
  Spanisch, Arabisch, Persisch und Türkisch.
- Der Assistent liest den Termin vor. Erst ein klares „Ja“ bucht ihn.
- Wörter, die auf einen Notfall hinweisen, führen zu einem festen
  Notfalltext und nicht zu einer Buchung.

**Für den Betrieb**

- Ein Live-Kalender im Browser. Doppelbuchungen sind ausgeschlossen.
- Jeder Anruf mit Mitschrift und eine Aufgabenliste für alles, was ein
  Mensch erledigen muss.
- Eigene Fragen, die der Assistent vor einer Buchung stellt.
- Arbeiten beim Kunden vor Ort: Der Assistent fragt nach der Adresse und
  bucht nur im Einzugsgebiet des Betriebs.
- Eine Warteliste: Ein frei gewordener Termin wird den Wartenden
  angeboten und so lange für sie reserviert.
- Eine Einrichtung in Schritten, die mit einem Testanruf endet, und der
  Import des bisherigen Terminbuchs.

**Für Kundinnen und Kunden**

- „Meine Termine“: eine Seite ohne Passwort und ohne App. Anmeldung mit
  Mobilnummer und Code, Termine ansehen, verschieben und absagen.
- Bestätigung per SMS oder E-Mail und eine Erinnerung zwei Tage vor dem
  Termin. Eine Nachricht nennt weder die Art des Termins noch die Person,
  bei der er stattfindet.

**Die Daten des Betriebs**

- Die Daten jedes Betriebs sind in der Datenbank selbst von denen aller
  anderen getrennt.
- Aufbewahrungsfristen legt der Betrieb fest. Auskunft, Löschung und
  Exporte sind eingebaut, und jede Änderung steht in einem Protokoll.
- Ein Zugriff des Betreibers zur Unterstützung ist nur lesend, zeitlich
  begrenzt, braucht einen Grund und ist für den Betrieb sichtbar.

**Was noch aussteht**

Eine echte Telefonnummer mit Sprache und die ersten echten Anrufe, der
erste Pilot, der Versand echter SMS und E-Mails, die Durchsicht der
übrigen sechs Sprachen durch Muttersprachler, die Prüfung der
Datenschutzunterlagen durch eine Anwältin oder einen Anwalt und der
Betrieb auf einem Produktionsserver.

Dieses Repository enthält nur Informationen über YaraTel. Der Quellcode
ist nicht öffentlich.
