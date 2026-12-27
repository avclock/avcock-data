# Privacy Policy — AvClock

> This is a copy of AvClock's Privacy Policy. The current version is always at <https://avclockapp.com/privacy>, and that version controls if the two ever differ.

_Last updated: December 27, 2026_

This policy explains what information the AvClock app (for iPhone, iPad, Mac, and Apple Watch, including its widgets) and the avclockapp.com website handle, and what happens to it. AvClock is run by an independent developer operating as AvClock ("we," "us").

**The short version:** the App has no accounts, no analytics, and no advertising, and it never sends your personal information to us. The website keeps simple, anonymous visit counts. If you email us, we receive your email. We do not sell or share personal information, and we never use it for advertising.

## Information we collect

**Through the App: none, on our end.** The App does not transmit any personal or device information to us. It has no user accounts, analytics, crash reporting, or advertising. Location is processed only on your device (see Location, below) and is never sent to us or to anyone else, including in the Home Screen widgets. When the App fetches the public information described below, the service it asks sees your device's IP address, as it would with any internet request. We never receive it.

**Through the website:** anonymous, aggregate visit counts, described under "This website" below.

**When you contact us:** whatever you choose to include in your email, described under "Email and support" below.

## Location

If you allow location access, the app uses your location **only on your device** to find nearby airports and show your local time — this includes the Home Screen widgets, which read your location on-device the same way. It is never sent to us or to anyone else. While the App is open, the Nearby row uses the same on-device location to show the airport closest to you. If you turn on Arrival Alerts (off unless you turn it on), the App asks for location access set to Always so iOS can tell it when you arrive at or leave an airport; after about 30 minutes at one, the App shows a notification scheduled on your device. iOS does this watching on your device, and your location is still never sent to us or to anyone else. Turning Arrival Alerts off stops it. You can deny or revoke location access at any time in iOS Settings; the rest of the app keeps working.

## Weather data

When you view weather for an airport, the app requests publicly available aviation weather (METAR/TAF) from NOAA. The only information sent is the airport's public identifier code: no personal or device information, and that request is never associated with a user profile or stored by us; NOAA's own privacy practices govern the data they receive.

## Local weather (WeatherKit)

The app also shows general, plain-language weather conditions using Apple's WeatherKit. This sends the airport's public coordinates (not your personal location) to Apple to retrieve conditions. WeatherKit's handling of this request is governed by Apple's own privacy policy.

## Airport status data

When you view an airport's status, the app fetches the FAA's public National Airspace System status feed and the FAA Command Center's public advisory list, which is how a nationwide ground stop is announced. Neither request is airport-specific: the advisory request carries only the date, and no airport code or other information about you is sent. Airport amenity information is bundled with the app / cached on-device and involves no network request at all.

## Airport list and sale updates

The App comes with its airport and heliport list. From time to time it checks a public file on GitHub for a newer list and downloads it if there is one, and on iPhone and iPad it reads a small file there that says whether Premium is on sale. These files are the same for everyone. The requests carry no account, no identifier, no location, and none of your saved airports; GitHub receives your device's IP address with them, under GitHub's own privacy statement.

## My Flights

My Flights lets you manually enter your own flight information (airline, flight number, airports, date and time, notes). This is entirely local: stored only on your device, never transmitted to us or anyone else. It is not live flight tracking. If you choose to add a flight to your calendar, the app requests calendar access and creates an event using Apple's EventKit framework; this only happens for flights you explicitly choose to add, and calendar access is governed by iOS's own permission system, which you can revoke at any time in Settings.

**Boarding pass scanning.** If you choose to scan a boarding pass, the app asks for camera access (iOS shows its own permission prompt, which you can change any time in Settings) and reads the pass's barcode on your device. You can also import a screenshot or PDF of a pass that you pick yourself. Only the flight details (airline, flight number, airports, date, seat, and confirmation code) are saved, to My Flights on your device. The passenger name in the barcode is not saved. Nothing from the scan is sent to us or anyone else, and it is never used for marketing, advertising, or tracking.

**Importing and exporting flights.** If you choose Import from Calendar, the app reads your calendar events for the year ahead on your device to find flights (events naming two airport codes) and shows you what it found before adding anything. You can also import a file or text you choose. Export creates a calendar (.ics) or AvClock flights file on your device for you to share wherever you choose. None of this sends information to us. If you set a leave-by alert (Premium), the app asks Apple Maps for the drive time from your current location to the departure airport; that request goes to Apple under Apple's privacy policy, never to us, and the alert itself is a notification scheduled on your device. Arrival weather comes from the same public aviation weather forecasts the app already shows. Cabin Altitude reads your iPhone's barometer, with Motion & Fitness permission, only while that screen is open; the reading is shown and never saved or sent.

## On-device features

Spotlight search results for airports, the departure countdown on your Lock Screen and in the Dynamic Island, widgets, and your saved airports and settings are created and stored on your device by iOS and macOS. Your saved airports and settings may be included in your own device or iCloud backups, which Apple handles under its own privacy policy. None of this is sent to us.

## Currency converter

The optional currency converter requests exchange-rate data from Frankfurter, which sources rates from the European Central Bank. No personal or device information is sent: only the currency codes needed for the conversion. These rates are published for informational purposes and are not intended for use in actual currency transactions.

## Third-party links

The app may link to third-party websites and apps (for example, an independent TSA wait-time estimator, or Uber and Lyft for ride requests) that open in your device's browser or in those apps directly, after you confirm where applicable. We do not control these destinations, and once you leave the app, your interaction with them is governed by their own privacy policy, not this one.

## Purchases

AvClock Premium is a one-time in-app purchase processed by Apple. All payment processing is handled by Apple; the app never sees or stores your payment details.

## Offer codes

If you redeem an offer code, such as a military or student discount, Apple handles the redemption and tells the App only that Premium is unlocked. We can see aggregate counts of how many times each code has been redeemed in App Store Connect, but not who redeemed it.

## This website

avclockapp.com keeps simple, anonymous visit counts so we can see which pages are useful. For each event, it stores only a running total and the time it last happened, grouped by:

- the page viewed, and whether it was scrolled to the end

- the referring website's domain (for example google.com), or "direct"

- the domain of an outside link that was clicked, and, for App Store discount-code links, the app and code (for example avclock/MILITARY)

- clicks on the share button and uses of the interactive demos

The site uses no cookies, no advertising or third-party analytics, and no fingerprinting, and it does not store your IP address, browser details, or anything else that identifies you or links one visit to another. Requests from obvious automated crawlers are ignored. The site is hosted by Cloudflare, which processes connection data such as IP addresses to deliver pages and protect the site from abuse, under Cloudflare's privacy policy. Third-party sites you reach from links on this site, including referral links, have their own privacy policies.

## Email and support

If you email us, we receive your email address and whatever you write, and we use it only to reply, help you, and improve the App. We don't add you to any mailing list, and we don't share your email with anyone except as the law requires. We keep messages only as long as they're useful for that purpose, and you can ask us to delete them at any time. Our email is provided by Proton, which handles it under its own privacy policy.

## Your rights

Because the App sends us nothing, there is no App data on our side to access, correct, or delete; everything it stores is on your own device, and deleting the App deletes it. The website's counts are anonymous and can't be tied to you. For anything else we hold, which is only email you've sent us, you can ask us to access, correct, delete, or stop using it, or to give you a copy, by emailing avclock@protonmail.com. We won't treat you differently for asking.

**Legal bases (EU and UK).** Where the GDPR or UK GDPR applies, we keep website counts on the basis of our legitimate interest in understanding which pages are useful, in a way designed not to identify anyone, and we handle email on the basis of our legitimate interest in answering you. You can object at any time, and you can complain to your local data-protection authority.

**U.S. state privacy laws.** We do not sell personal information, share it for cross-context behavioral advertising, or use it for profiling or targeted advertising, and we do not knowingly collect sensitive personal information. Because we don't track visitors across sites, there is nothing for a Global Privacy Control signal to switch off, but we treat it as a valid opt-out request all the same.

## Where information is processed

We operate from the United States. Website requests and email are handled by Cloudflare and Proton, which may process data in the United States and other countries under their own safeguards.

## Security

We keep what we hold to a minimum, which is the best protection there is. We use reputable providers and reasonable safeguards, but no method of transmission or storage is completely secure.

## Children

The App and website are not directed at children under 13, and we do not knowingly collect personal information from anyone, including children under 13. If you believe a child has emailed us personal information, contact us and we will delete it.

## Changes

If this policy changes, we'll post the updated version here with a new "Last updated" date. If a change is material, for example if the App ever began sending information to us, we'll describe it clearly here and in the App's release notes before it takes effect.

## Contact

Questions or requests about privacy: avclock@protonmail.com.
