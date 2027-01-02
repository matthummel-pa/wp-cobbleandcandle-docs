# Locations & hours

**Guests see whether you are open right now, without calling to ask.** Set your week once, add holiday hours when they change, and the header, booking form and search listing follow.

![Screenshot: the Locations page, with opening hours, holiday hours and directions for each house.](images/locations-page.webp)

## Set up your first location

1. Go to **Locations → Add location**.
2. Type the name of the house.
3. Fill in **Address & contact** in the right-hand panel.
4. Fill in **Opening hours**.
5. Choose how guests book under **Reservations & ordering**.
6. Publish.
7. Check the header on your site. It should show the right status for the time now.

## How it works

Each **location** (“house”) has its own address, phone, email, hours, booking mode and map. With more than one, guests pick a house in the header and the whole site follows: hours, phone, directions and the booking form.

## Add or edit a location

**Locations → Add location.** In the editor's right-hand settings panel (the sidebar), open:

- **Address & contact**: street, town, phone, bookings email (requests for this house go here), map coordinates (optional; used for Google’s map pin).
- **Opening hours**: open and close per day, or *Closed* (closing after midnight, such as 01:00, is fine), and **holiday hours**: specific dates that override the week (Christmas Eve 17:00–21:00, New Year’s Day closed).
- **Reservations & ordering**: *Booking form on this site*, *OpenTable widget*, *Resy widget* or *Bookings by phone*, plus booking and online-ordering links.
- **Getting there**: parking, transit and accessibility notes shown on the location page and Reservations.
- **Payments accepted**: what this house takes, if it differs from the site-wide list ([below](#payments-accepted)).

## Payments accepted

Each location can say what it takes: edit the location and open **Payments accepted** in the sidebar. Tick the methods that house accepts and, if useful, add a short note (“Cards only, no cash”). They show on that location's page and in its tab on the Locations page, as plain text under the hours and notes, and in its search listing.

Leave every box empty and the location shows the list from **Settings → Theme Settings → Brand → Payments** instead, so a site where every house takes the same payments only has to set it once. A location with its own list shows exactly that list and its own note (the site-wide note is not borrowed).

## “Open now”

The header shows *Open · closes 11pm*, *Closing soon*, or *Closed · opens 5:30pm*. It’s worked out in the visitor’s browser from your hours and your site timezone, so it stays correct even on cached pages. Times follow **Settings → General → Time format** (12- or 24-hour).

**Wrong day or time?** Set a city (not a UTC offset) under Settings → General → Timezone.

## Table slots

The native booking form offers times from opening until **90 minutes before closing**, every 30 minutes. Developers can change both (see [Developers](developers.md)).

## Common questions

### How do I close for one day?

Edit the location, open **Opening hours** and add that date under **holiday hours** as closed.

### We close after midnight. Does that work?

Yes. Enter the real closing time, such as 01:00.

### Do I need more than one location?

No. One is enough. The location switcher is for places with several houses.

## Next steps

- Choose how guests book: [Reservations](reservations.md)
- Link ordering and booking services: [Booking, ordering and other services](integrations.md)
- See what Google reads: [SEO](seo.md)

Need a hand? Check [Troubleshooting](troubleshooting.md), or open **Settings → Theme Settings → Create a ticket**.
