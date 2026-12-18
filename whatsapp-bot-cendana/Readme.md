# AI WhatsApp Chat Bot for Cendana Music Studio

![AI WA Cendana Music Studio Picture](https://brillyarma.github.io/assets/img/RAG-Retriever-LLM.png)

> A WhatsApp assistant for a small music studio. It answers customer questions, checks the calendar, works out the price and books sessions without an admin typing a single reply.

| At a glance | Details |
|---|---|
| **Role** | AI Automation Engineer |
| **Period** | 2026 |
| **Type** | AI automation (n8n) |
| **Context** | Client project for a small music studio |
| **Team** | Solo |

## Tech stack

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white) ![Google Calendar API](https://img.shields.io/badge/Google_Calendar_API-4285F4?style=flat&logo=googlecalendar&logoColor=white) ![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?style=flat&logo=googlesheets&logoColor=white) ![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=flat&logo=whatsapp&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white) ![Private inference server](https://img.shields.io/badge/Private_inference_server-555555?style=flat)

## Results

- **89%** of the booking steps are now handled automatically. This counts steps in the booking process that no longer need an admin (price questions, house rules, availability checks, recording the booking, calculating the total, complaints and survey, the daily renter list). Payment is the one part left manual, on purpose.
- **Rp120,000 per month (~US$7)** in extra staffing the owner no longer needs. The owner had planned to pay Rp30,000 a week for someone to cover the WhatsApp channel.
- **Replies at any hour.** Customers get an answer straight away instead of waiting for an admin who may be busy.

## The problem

Cendana Music Studio ran its WhatsApp by hand. Every question about prices, rules or free slots, and every booking, went through an admin. When the admin was busy, replies could take hours, and it was easy to misread a date or a time while checking the schedule by eye. The owner was planning to pay someone extra just to look after the chat.

## The solution

I built an n8n workflow that connects WhatsApp to an AI model running on a private server. The assistant answers from the studio's price list and rules, and checks Google Calendar for free slots. It works out the total, discounts included, and writes each confirmed booking to the calendar and a spreadsheet.

Payment stays manual. The owner prefers to be paid at the studio after the session, so I left that part alone.

**What it handles**

- Price answers with weekday and weekend rates, add-ons and package discounts.
- Questions about facilities, how to book and studio rules.
- Availability checks on Google Calendar, with other times suggested when a slot is taken.
- A summary for the customer to confirm before anything is saved.
- Complaints and a short satisfaction survey.
- A renter list in Excel, sent to the owner every morning at 07:00.

## How it works

```mermaid
sequenceDiagram
    actor C as Customer
    participant N as n8n workflow
    participant R as Redis (chat memory)
    participant A as AI model (private server)
    participant G as Google Calendar
    participant S as Google Sheets

    C->>N: Asks about prices or wants to book
    N->>R: Load recent messages
    N->>S: Read price list and rules
    N->>A: Message, context and price list
    A-->>N: Reply
    N-->>C: Answer, plus the booking form
    C->>N: Sends booking details
    N->>A: Check the details for mistakes
    N-->>C: Summary, asks for confirmation
    C->>N: Confirms
    N->>G: Is this slot free?
    alt Slot is taken
        N-->>C: Apology and times that are free
    else Slot is free
        N->>G: Create the event
        N->>S: Add the booking
        N-->>C: Booking summary
    end
```

The order matters here. The assistant repeats the details back and waits for a confirmation before it touches the calendar. A wrong detail is fixed in the chat instead of turning into a wrong booking.

### Architecture

```mermaid
flowchart LR
    C(["Customer on WhatsApp"]) <--> N["n8n workflow"]
    N <--> R[("Redis<br/>short-term chat memory")]
    N <--> A["Private inference server<br/>AI model"]
    N <--> G["Google Calendar<br/>availability and bookings"]
    N <--> S["Google Sheets<br/>price list, rules, renter list"]
    N --> P[("PostgreSQL<br/>interaction log for analysis")]
    N -->|"07:00 every day"| O(["Owner receives the renter list as Excel"])
```

## Key decisions

| Decision | Why |
|---|---|
| **Prices and bookings live in Google Sheets** | The owner can change a price or look through the renter list without touching a database or asking me. |
| **Google Calendar decides what's free** | Each confirmed booking becomes an event under the renter's name, and every new request is checked against it. Overlapping bookings get turned down in the chat, and no one has to read dates and hours off a list by eye. |
| **Confirm first, check second** | The assistant repeats the details back before it touches the calendar, so mistakes are caught early. |
| **Payment stays manual** | The owner takes payment at the studio after the session, so there is nothing for the workflow to verify. I only automated what the business needed. |
| **Redis for conversation memory** | It holds each customer's recent messages for a short while, so the assistant remembers what was already said and doesn't ask the same thing twice. |
| **The AI runs on a private server** | Chats include names, phone numbers and booking details. A private inference server keeps that data on a server we control instead of sending it to an outside AI provider. |
| **PostgreSQL for studying usage** | I log interactions so I can see what customers actually ask and improve the assistant from there. |

## Challenges and lessons

**Details that don't agree.** People type booking details however they like. In one sample chat the time range was 2 PM to 6 PM, but the duration said 2 hours. The assistant caught it and asked which one was right before working out the price.

**Partial overlaps.** A request can clash with an existing booking only in part. If 3 PM to 7 PM is taken, a request for 6 PM to 9 PM has to be refused as well. The assistant apologizes and offers times outside the booked slot.

## Evidence

| ![Price question](img/price_question.jpg) | ![Calendar check](img/availability_check.jpg) | ![Booking summary](img/booking_summary.jpg) |
|---|---|---|
| *Price question* | *Availability check* | *Booking summary* |

Screenshots of a sample booking chat, with customer details removed, can be shared on request.

## Where this fits

The same setup works for any business that runs on appointments or rentals: salons, clinics and doctors' practices, sports courts (football, padel), photo and recording studios, meeting rooms and co-working spaces, equipment and vehicle rental, barbershops and spas, tutoring and coaching sessions.

## Need something similar?

I build web applications and automation workflows that fit how your team or business actually works. Available for remote freelance work (GMT+7).

📬 `brilly.arma@gmail.com`

🌐 [Portfolio website](https://brillyarma.github.io/) · [← Back to all projects](../README.md)
