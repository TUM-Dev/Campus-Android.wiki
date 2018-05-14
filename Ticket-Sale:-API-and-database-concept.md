# Database Tables

* Events: eventId, name, date, time, location, price, #tickets total, #tickets free
* Tickets: eventId, ticketNr, randomString, memberId, validFlag

# API Endpoints

## Get All Events

GET - https://app.tum.de/Api/ticket/events/

Return: all events including name, event ID, date and time, location, price, number of available tickets

## Create New Event

POST - https://app.tum.de/Api/ticket/events/

Params: name, date and time, location, price, number of available tickets

Create random strings for all tickets (or later as needed?)

Return: event ID of new event

## Buy Ticket

POST - Api/ticket/events/'eventid'/buy/

Params: member ID

1. createTicket(Matrikelnummer, EventID)
2. updateTicketCounter()
3. sendPurchaseSummaryMail(email_address)

Return: Ticket as QR Code

## Get Tickets for Student

GET - https://app.tum.de/Api/ticket/'memberid'/ 

Return: all purchased tickets for a member ID

## Check Ticket Validity

GET - https://app.tum.de/Api/ticket/events/'eventid'/tickets/

Param: Ticket as QR Code

Invalidate ticket to avoid repeated usage

Return: true or false

***
