# FAQ

**Short answers before you buy and while you run your site.** Something broken? Go to [Troubleshooting](troubleshooting.md).

## Before you buy

### What do I need to run it?

WordPress 6.9 or newer and PHP 8.3 or newer. Ask your host if you are not sure which PHP version you have.

### Do I need a page builder?

No. Everything is WordPress blocks and the Site Editor. No Elementor, no ACF.

### I only have a bar or a café. Is it too much?

No. Sections only appear when you have content for them. No rooms means no Rooms page, no Stay button and no “Stay with us”.

### Can I use it for several restaurants?

Yes. Add each one as a location. Guests choose a house in the header, and hours, menus, phone and booking follow. See [Locations & hours](locations-and-hours.md).

### Can guests pay online?

Not in this version. Table and room bookings are requests you confirm. For deposits, send a payment link. For takeaway, link your online-ordering system (Toast, Square, ChowNow) on each location.

### Is it accessible?

It is built and tested for WCAG 2.2 AA: keyboard, screen readers, contrast, 44 px targets and reduced motion. Your own photos, PDFs and colour changes matter too, so no theme can promise legal compliance by itself.

### Does it support other languages?

Yes. Every string is translatable (`.pot` files included, WPML and Polylang compatible), and right-to-left languages are supported.

### Can an agency use it for clients?

Yes. The theme and plugin are GPL. See your store licence for how many sites it covers and the support terms.

### Where can I see it or buy it?

[Try the live demo](https://cobbleandcandle.matthummel.com/), then [see plans and pricing](https://matthummel.com/wordpress/restaurants/cobble-candle/#pricing).

## Licence and updates

### What does my licence key do?

It unlocks every feature, and brings updates and support while it is active. From version 1.12.0, a site with no key runs the menu features, header, footer and blog, and everything else is marked **Pro**. Nothing you saved is deleted. It comes back when you enter a key.

### How do I get updates?

With an active licence, updates appear under **Dashboard → Updates**. You can also upload the newer theme zip. See [Updating](getting-started.md#updating).

### Will my content survive a theme change?

Yes. Locations, menus, events, rooms and bookings live in the Cobble & Candle Core plugin and the database.

## Running your site

### Does it work with Yoast or Rank Math?

Yes. Restaurant, menu, event and room data join their schema graph. See [SEO](seo.md).

### Does the theme use AI?

Only if you want it to. `llms.txt`, crawler rules and the read-only assistant tools call no AI service. The staff helpers and the guest chat need WordPress 7.0 or newer and your own account with an AI provider, which bills you. See [AI helpers, guest chat and assistant requests](ai.md).

### Which caching plugins work?

LiteSpeed Cache, WP Rocket and host caches. “Open now”, the chosen location and form tokens are handled so cached pages stay correct.

### Can I have a blog?

Yes. The Journal has categories, a featured post, search, press quotes and diner write-ups, reading time, share buttons and a newsletter form. See [The Journal](journal.md).

### Which email services does the newsletter form work with?

- **Mailchimp:** directly, with an API key.
- **Brevo, MailerLite, Kit, Buttondown and most others:** through their form address.
- **Constant Contact:** through its pasted form code or a link to its sign-up page.
- **None:** keep the list on your site and download it.

See [Newsletter, share buttons and social links](newsletter.md).

### Why does a dish, event or room not open in the block editor?

On purpose. They open as a plain form with every detail in one place. Developers can switch this back with the `cobble_classic_form_types` filter.

### Do the social icons slow the site down?

They add no extra requests. The icons (Simple Icons, CC0) are drawn in the page itself, with no icon font. Choose yours under **Theme Settings → Social & sharing**.

## Still have a question?

[Get help](support.md) from inside WordPress or by email.
