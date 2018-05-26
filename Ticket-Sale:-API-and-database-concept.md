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


## Event Information

### Get information for all events.

GET api/event/list

**Parameters:**

* earliest (optional) -> only return events that happen at or after the specified timestamp
* latest (optional) -> only return events that happen at or before the specified timestamp
* id (optional) -> only return event with the defined ID

Response { { “event”: “$eventID”, “title”: “...”, “description”: “...”, “file”: “$PictureLink”, “locality”: “...”, “date”: $timestamp, “link”: “$url” }, {"event": "$eventID2", ...}, ... }

### Fuzzy search for an event. Only returns information shown in the single cards of the event overview.

GET api/event/list/search

**Parameters:**

* search_string (required)

Response { {“event”: “$eventID”, “title”: “...”, “description”: “...”, ... }, {"event": "$eventID2", ...}, ... }

## Ticket Information

### Get list of purchased tickets for a particular user. Return value for ticketList is null if no tickets have been purchased.

GET api/event/ticket/my

**Parameters:**

* event_id (optional) -> only return ticket for one certain event

Response { {"event": "$eventID", “ticket_payment”: $paymentType, “code”: “$ticketCode”, “ticket_type”: “$ticketType” }, {"event": "$eventID2", “ticket_payment”: $paymentType, “code”: “$ticketCode”, “ticket_type”: “$ticketType” } }


### Check the validity of a ticket for a certain event

GET api/event/ticket/validate

**Parameters:**

* event_id (required) -> event that the ticket is associated with
* code (required) -> ticket code

Response { "valid": true }

## Ticket Reservation

### Reserve a ticket when user enters payment process. User will receive a ticket ID that they can use to perform the purchase later on.

POST api/event/ticket/reserve

**Parameters:**

* member_id (required): ID of student
* ticket_type (required): ID of ticket type (-> implies eventID)

Response { “ticket_history”: $ticketID }

### Cancel a previous reservation.

POST api/event/ticket/reserve/cancel

**Parameters:**

* ticket_history (required) -> ticket ID

Response { “success”: true }

## Ticket Payment
### Buy a ticket that was reserved beforehand.

POST api/event/ticket/payment/purchase

**Parameters:**

* ticket_history (required) -> ticket ID retrieved before from ticket reservation
* payment_information (required) -> includes payment_type; contains data required to perform purchase; content depends on payment_type

Response { “event”: “$eventID”, “ticket_payment”: $paymentType, “code”: “$ticketCode”, “ticket_type”: “$ticketType” }