# Database Tables

### TBL1: event

**Columns:**

| event (INT/PK/AI) | file (INT/FK) | title (STRING) | description (STRING) | locality (STRING) | date (DATETIME) | link (STRING) |
| --- | --- | --- | --- | --- | --- | --- |

### TBL2: ticket_type

**Columns:**

| ticket_type (INT/PK/AI) | event (INT/FK) | price (DOUBLE) | contingent (INT) |
| --- | --- | --- | --- |

### TBL3: ticket_history

**Columns:**

| ticket_history (INT/PK/AI) | member (INT/FK) | ticket_payment (INT/FK) | ticket_type (INT/FK) | purchase (TIMESTAMP) | redemption (TIMESTAMP) | created (TIMESTAMP/CT) | code (STRING) |
| --- | --- | --- | --- | --- | --- | --- | --- |

### TBL4: ticket_payment

**Columns:**

| ticket_payment (INT/PK/AI) | name (STRING) | min_amount (DOUBLE) | config (STRING) |
| --- | --- | --- | --- |

# API Endpoints

* list
* mytickets
* reserveticket
* pay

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

POST - https://app.tum.de/Api/ticket/my
params:
chatAuthentication

Return: all purchased tickets for a member ID

TODO: create issue

## Check Ticket Validity

GET - https://app.tum.de/Api/ticket/events/'eventid'/tickets/

Param: Ticket as QR Code

Invalidate ticket to avoid repeated usage

Return: true or false

TODO: create issue

***