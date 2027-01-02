# Reservations

**Guests ask for a table at any hour, and you stay in control of the floor.** Use the built-in request form, link the service you already pay for, or show a call button. Each house can work its own way.

![Screenshot: a table request form with time slots, beside the opening hours.](images/table-request-form.webp)

## Start taking requests

1. Edit the location and open **Reservations & ordering**.
2. Pick how guests book under **How guests book**.
3. Paste your **Booking page link**, if you use a service.
4. Set the **bookings email** under **Address & contact**.
5. Save the location.
6. Send a test request from your phone.
7. Look for it under **Messages**.

## Ways to book

Each location chooses a booking mode (**Locations → the house → Reservations & ordering**):

| Mode | What guests see |
| --- | --- |
| **Booking form on this site** | Date, party size, real time slots from your hours, seating and occasion, then a request. |
| **OpenTable** / **Resy** | Your provider’s widget, loaded only when the guest clicks *Check availability* (keeps the page fast and private). Paste your booking URL. |
| **Bookings by phone** | A large call button with your number and calling hours. |

## What happens to a request

1. The guest sees “Request sent. The house will confirm your table by email or phone.”
2. You get an email at the location’s **bookings email** (or the site admin email).
3. The request is also saved under **Messages** in the dashboard, even if the email fails.
4. You confirm with the guest by reply or phone.

Requests are just that: requests. Nothing is charged and your tables aren’t blocked automatically, so you stay in control of the floor.

## The newsletter tick box

The form asks guests whether they would like the newsletter. The answer is always written in the request email ("Newsletter: Yes"). If you have set up **Theme Settings → Newsletter** with *Mailchimp with an API key* or *Keep the list on this site*, a guest who ticks the box is also added to that list (to Mailchimp's double opt-in if you left it on). With the other newsletter options the tick is only recorded in the email, because those services take sign-ups in the visitor's own browser.

## Messages

**Messages** lists every table request, private-dining inquiry, contact message, event sign-up and event question with its house and whether the email went out. Open one to read it and **Reply by email**. Messages older than 12 months are deleted automatically; change that under Settings → Theme Settings → Brand → *Keep guest messages for (months)*.

## Spam protection

Every form has a hidden honeypot field and a per-connection limit (5 messages per 10 minutes; 3 for room bookings and event sign-ups). Fields also have length limits: name 200, email 254, phone 40 and message 4,000 characters. Longer entries are rejected instead of being saved and emailed. Behind Cloudflare, see [Developers](developers.md#client-ip-behind-a-proxy).

## Common questions

### Does the form confirm a table by itself?

No. It sends you a request. You confirm by email or phone.

### What if the email never arrives?

The request is still saved under **Messages**. Run the test email at **Tools → Cobble & Candle status** to find the cause.

### Can I use SevenRooms, Tock or another service?

Yes. See [How guests book](integrations.md#how-guests-book).

## Next steps

- Set the hours that time slots come from: [Locations & hours](locations-and-hours.md)
- Link another service: [Booking, ordering and other services](integrations.md)
- Send requests to a CRM or spreadsheet: [Send requests to another system](webhooks.md)

Need a hand? Check [Troubleshooting](troubleshooting.md), or open **Settings → Theme Settings → Create a ticket**.
