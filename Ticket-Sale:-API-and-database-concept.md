# Database Tables

### TBL1: Events -> We can reuse the information from the TBL:news

**Columns:**

| Event-ID (INT) | News-ID (INT) |
| --- | --- |

### TBL2: Ticket Types -> one event can have several ticket types (necessary?)

**Columns:**

Ticket-Type-ID (INT) | Event-ID (INT) | Price (FLOAT) | Contingent (INT) | Available (INT)
| --- | --- | --- | --- | --- |

### TBL3: Purchase History

**Columns:**

Purchase-ID (INT) | Student-ID (INT) | Date-of-Purchase (DATE) | Date-of-Redemption (DATE) | Payment-Type-ID (INT) | Ticket (STRING)
| --- | --- | --- | --- | --- | --- |

### TBL4: Payment Types

**Columns:**

Payment-Type-ID (INT) | Name (STRING) | Min-Amount (FLOAT)
| --- | --- | --- |

# API Endpoints

## Get All Events

GET - https://app.tum.de/Api/ticket/events/

Return: all events including name, event ID, date and time, location, price, number of available tickets

[Issue](https://github.com/TCA-Team/TumCampusApp/issues/815)

## Create New Event

POST - https://app.tum.de/Api/ticket/events/

Params: name, date and time, location, price, number of available tickets

Create random strings for all tickets (or later as needed?)

Return: event ID of new event

[Issue](https://github.com/TCA-Team/TumCampusApp/issues/817)

## Buy Ticket

POST - Api/ticket/events/'eventid'/buy/

Params: member ID

1. createTicket(Matrikelnummer, EventID)
2. updateTicketCounter()
3. sendPurchaseSummaryMail(email_address)

Return: Ticket as QR Code

TODO: create issue

## Get Tickets for Student

GET - https://app.tum.de/Api/ticket/'memberid'/ 

Return: all purchased tickets for a member ID

TODO: create issue

## Check Ticket Validity

GET - https://app.tum.de/Api/ticket/events/'eventid'/tickets/

Param: Ticket as QR Code

Invalidate ticket to avoid repeated usage

Return: true or false

TODO: create issue

***