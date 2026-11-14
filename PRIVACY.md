# Tripmaxxing — Privacy Policy

**Effective date:** 14 November 2026
**App:** Tripmaxxing: Trip Planner (Android package `com.s0ulsh3ll.tripmaxxing`)
**Developer:** Rishabh Dahiya
**Contact:** rishabhdahiya.work@gmail.com, or [open an issue on GitHub](https://github.com/S0ul-Sh3ll/Tripmaxxing-Public/issues)

This policy explains what information Tripmaxxing ("the app", "we") handles, why, and who it is shared with. Tripmaxxing is a travel planner that keeps your trips on your phone.

## Summary

- You do **not** need an account. We do **not** run any servers, and we never receive your trips or any personal information.
- Your trips, notes, costs, tickets and photos are stored **only on your phone**.
- When you add a Google Maps link or search for a place, the place name or coordinates are sent to **open map services** (OpenStreetMap, Wikimedia and others listed below) to show the place, its photo or a route.
- The app shows ads from **Google AdMob**. Google may collect device information, such as your advertising ID and IP address, to show and measure ads. See [Ads](#when-the-app-goes-online) below.
- Reminders, "Paste a booking" and "Plan with your own AI" all work on your phone. Nothing from them is sent to us.

## What stays on your phone

Trips, days, cards, notes, costs, checklists, phone numbers you enter, tickets and photos you attach. You can delete any of it in the app; uninstalling removes all of it.

**Backups:**
- Android's own backup (if you have it turned on) saves your trips and cover photos to your Google account, under Google's terms. Tickets and map images are not included.
- "Back up all trips" saves a full file wherever you choose.

## When the app goes online

**1. Map links.** When you add a Google Maps link to a card, Tripmaxxing looks it up to show the place, its photo, or a route with travel time. These services receive your IP address and app version, plus what is being looked up:

| Service | Operator | Receives |
|---|---|---|
| Google (maps.app.goo.gl) | Google LLC | The short link, to expand it to a full link |
| Nominatim | OpenStreetMap Foundation | Place names or coordinates, and names you type in "Find on map" |
| Photon (photon.komoot.io) | komoot GmbH | The same place names, when Nominatim finds nothing (spelling-tolerant search) |
| OSRM routing (routing.openstreetmap.de) | FOSSGIS e.V. | Start and end coordinates |
| OpenStreetMap tiles (tile.openstreetmap.org) | OpenStreetMap Foundation | The map area around a place or route |
| Wikimedia Commons | Wikimedia Foundation | A place's coordinates or photo name |
| open.er-api.com | ExchangeRate-API | Nothing but the request for today's rates (see Exchange rates below) |

**Exchange rates.** About twice a day when you're online, the app downloads the latest exchange rates from open.er-api.com (ExchangeRate-API). The request contains nothing about you or your trips; it receives only your IP address and app version. The rates are kept on your phone for offline use. Rates you type yourself in Settings never leave the phone.

**Plan with your own AI.** The app never contacts an AI service. It writes a prompt that you copy or share to an AI app of your choice (ChatGPT, Gemini, Claude…); what you send there, and that app's answer, are covered by that app's privacy policy. When you paste the answer back, it is read on your phone.

**Link previews.** When you save a non-Maps link on a card (a theme park, a blog post), the app opens that page once, like a browser would, to fetch its preview picture. Photo picks from "Change photo" come from Wikimedia Commons (listed above).

Their privacy policies apply:
- [Google](https://policies.google.com/privacy)
- [OpenStreetMap Foundation](https://osmfoundation.org/wiki/Privacy_Policy)
- [komoot](https://www.komoot.com/privacy)
- [FOSSGIS](https://www.fossgis.de/datenschutzerklaerung/)
- [Wikimedia](https://foundation.wikimedia.org/wiki/Policy:Privacy_policy)
- [ExchangeRate-API](https://www.exchangerate-api.com/terms)

**2. Ads.** Tripmaxxing shows a banner ad from Google AdMob at the top of the trips, board, AI plan and settings screens. To serve and measure ads, Google may collect:
- device identifiers (such as the advertising ID),
- IP address and approximate location derived from it,
- information about ad interactions and the app.

In the EEA, the UK, Switzerland and other places where the law requires it, Google's consent form asks you first. You can change your choice any time in **About → Ad privacy choices**. You can also reset or delete your advertising ID in your phone's settings. See [how Google uses data from apps](https://policies.google.com/technologies/partner-sites).

## Sharing

When you share a PDF, text, day-card or recap images, or a trip file, they go only to the app you pick (for example WhatsApp or email).

**Share nearby** sends a trip straight from your phone to the phone you choose, over Bluetooth and Wi-Fi, using Google Play services' Nearby Connections. Both phones show the same code before anything is sent. The trip doesn't pass through any server. Android asks for the "Nearby devices" permission (on Android 11 and older this is shown as location, because Bluetooth scanning needs it); Tripmaxxing never reads or stores your location.

**Pasted bookings and imported lists.** "Paste a booking" reads the email text on your phone; it is never sent anywhere. A Google Takeout list you import is read on the phone; only the place names or links go to the map services above, like any pasted link.

**Reminders.** The app reminds you 15 minutes before each plan with a time, and 3 hours before flights. Reminders are worked out on your phone from your own trips; nothing is sent anywhere. Turn them off in Settings.

## Keeping and deleting data

The developer stores no data about you, so there is nothing to request or delete on our side. Everything the app keeps is on your phone: delete a trip in the app, or uninstall the app to remove all of it. The services listed above keep request logs under their own policies. For ad data, reset or delete your advertising ID in your phone's settings.

## Children

Tripmaxxing is not directed at children under 13.

## Changes

We will update this page if the app's data practices change, and change the date above.
