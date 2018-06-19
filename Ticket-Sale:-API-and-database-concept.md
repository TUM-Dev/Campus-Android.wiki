# Database Tables

### TBL1: event

**Columns:**

| event (INT/PK/AI) | file (INT/FK) | title (STRING) | description (STRING) | locality (STRING) | date (DATETIME) | link (STRING) |
| --- | --- | --- | --- | --- | --- | --- |

### TBL2: ticket_type

**Columns:**

| ticket_type (INT/PK/AI) | event (INT/FK) | price (DOUBLE) | contingent (INT) | description (STRING) |
| --- | --- | --- | --- | --- |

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

### 1. Get information for all events.

GET api/event/list/[i:id]?

**Parameters:**

* id (optional) -> only return event with the defined ID

Response [ { “event”: “$eventID”, “title”: “...”, “description”: “...”, “file”: “$PictureLink”, “locality”: “...”, “date”: $timestamp, “link”: “$url” }, {"event": "$eventID2", ...}, ... ]

### 2. Get information events in the defined timeframe.

GET api/event/list/[i:earliest]/[i:latest]

**Parameters:**

* earliest (required) -> only return events that happen at or after the specified **timestamp**
* latest (required) -> only return events that happen at or before the specified **timestamp**

Response [ { “event”: “$eventID”, “title”: “...”, “description”: “...”, “file”: “$PictureLink”, “locality”: “...”, “date”: $timestamp, “link”: “$url” }, {"event": "$eventID2", ...}, ... ]

### 3. Fuzzy search for an event. Only returns information shown in the single cards of the event overview.

GET api/event/list/search/[*:search_string]

**Parameters:**

* search_string (required)

Response [ {“event”: “$eventID”, “title”: “...”, “description”: “...”, ... }, {"event": "$eventID2", ...}, ... ]

## Ticket Information

### 4. Get list of purchased tickets for a particular user. Return value for ticketList is null if no tickets have been purchased.

GET api/event/ticket/my/[i:user]/[i:event]?

**Parameters:**

* event_id (optional) -> only return ticket for one certain event

Response [ {"ticket_history": "$ticketID", "event": "$eventID", “ticket_payment”: $paymentType, “code”: “$ticketCode”, “ticket_type”: “$ticketType” }, {"ticket_history": "$ticketID", "event": "$eventID2", “ticket_payment”: $paymentType, “code”: “$ticketCode”, “ticket_type”: “$ticketType” } ]

### 5. Get list of ticket types available for a certain event.

GET api/event/ticket/type/[i:event]

**Parameters:**

* event (required) -> event ID that the ticket types should be associated with.

Response [ { "ticket_type": $ticket_type1, "event": $eventID1, "price": $price1, "description": $description1 }, { "ticket_type": $ticket_type2, "event": $eventID2, "price": $price2, "description": $description2 } ]

### 6. Check the validity of a ticket for a certain event

POST api/event/ticket/validate

**Parameters:**

* event_id (required) -> event that the ticket is associated with
* code (required) -> ticket code

Response { "valid": true, "purchase": purchase_timestamp, "redemption": redemption_timestamp, "ticket_history": th_id, "firstname": "John", "name": "Smith" }

### 7. Redeem a ticket that has been validated before

POST api/event/ticket/redeem

**Parameters:**

* ticket_history (required) -> ID of the ticket that should be redeemed

Response { "success": true }

## Ticket Reservation

### 8. Reserve a ticket when user enters payment process. User will receive a ticket ID that they can use to perform the purchase later on.

POST api/event/ticket/reserve

**Parameters:**

* member_id (required): ID of student
* ticket_type (required): ID of ticket type (-> implies eventID)

Response { “ticket_history”: $ticketID }

### 9. Cancel a previous reservation.

POST api/event/ticket/reserve/cancel

**Parameters:**

* ticket_history (required) -> ticket ID

Response { “success”: true }

## Ticket Payment
### 10. Buy a ticket that was reserved beforehand.

POST api/event/ticket/payment/stripe/purchase

**Parameters:**

* ticket_history (required) -> ticket ID retrieved before from ticket reservation
* token (required) -> contains token generated on client side from credit data

Response { "ticket_history": "$ticketID", “event”: “$eventID”, “ticket_payment”: $paymentType, “code”: “$ticketCode”, “ticket_type”: “$ticketType” }