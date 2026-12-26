# Legal Case Tracker

**A single-file web app I built and use to follow every client proposal from first contact to signed engagement: live KPIs, cards and board by status, a follow-up agenda synced with Google Calendar, interaction log, and archive.**

*Seguimiento de casos para un despacho. Resumen en español al final.*

![Panel](captura-panel.png)

Open [`index.html`](index.html) in any browser. It starts in **demo mode** with fictitious cases; changes are kept in memory and reset on reload.

## The problem

In a small practice, proposals die quietly. A client says "I'll think about it", nobody calls back, and two weeks later the matter is lost. I needed one place that answers each morning: what is waiting for a client, what is waiting for me, which follow-ups are overdue, and how much in fees is at stake.

## What it does

| Area | Detail |
| --- | --- |
| Pipeline | Five states with clear definitions: to complete (internal data missing), awaiting reply, active case, declined, archived |
| KPIs | Open cases, fees at stake, overdue follow-ups, follow-ups this week; a stacked bar shows fees by state |
| Alerts | Cases with no movement for 14+ days and follow-up dates already past are flagged on the card and in the summary sentence |
| Agenda | Follow-ups grouped as overdue / today / upcoming, with one-click "+2 days" or "+1 week" rescheduling |
| Interaction log | Each call, WhatsApp, email or meeting becomes the "last action", enters the history, can change the state and sets the next follow-up |
| Declined cases | A required reason ("price", "chose another lawyer"…) so losses can be analysed |
| Archive | Out of the active pipeline and the fee totals, restorable |
| Google Calendar | Creates, updates and deletes one event per follow-up through the Calendar connector, with error messages for each connector state (re-auth, missing connector, policy block) |

## How it is built

- One HTML file, no framework or build step; vanilla JavaScript and CSS with light and dark themes.
- In production it runs as a Claude artifact: cases live in the artifact's database (real-time `onSnapshot` updates) and the calendar goes through the Google Calendar MCP connector.
- The public version adds a demo layer: an in-memory database with the same interface (`collection().doc().update/set/delete`, `onSnapshot`) loaded with fictitious cases. Set `MODO_DEMO = false` to use the real database inside claude.ai.

## Privacy

Real cases never lived in this file: they are stored in the artifact's database, which is not published. Every name, date and amount in the demo is invented.

## Resumen en español

Aplicación de un solo archivo que uso para dar seguimiento a cada propuesta: cifras clave, fichas y tablero por estado, agenda de seguimientos sincronizada con Google Calendar, registro de gestiones con historial, motivos de no aceptación y archivo. La versión pública abre en modo demostración con casos ficticios.

---
Roberto Calderón · Abogado de la República de El Salvador
