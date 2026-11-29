---
layout: privacy.njk
title: Acme Ride Privacy Policy
description: How Acme Ride handles your ride, location, health, and sensor data, and what you choose to share with Strava.
updated: 2026-11-29
---

Acme Ride records your GPS route, heart rate, speed, cadence, and radar alerts during a ride. Your ride history, the routes you import, and GPX route files are stored only in Acme Ride's private storage on your device.

Acme Ride asks for While Using the App access to record your route. That's enough to keep an in-progress recording running if you lock your phone or switch apps mid-ride, so Acme Ride never asks for Always access. GPS stays off when you aren't recording, with two exceptions. If you've already allowed location access, the New Ride sheet takes a single location fix to show your local weather when you haven't chosen a route, and the Routes map takes one to center the map on you.

Acme Ride reads your heart rate, resting heart rate, and date of birth from Apple Health to calculate your personal HR zones. It reads your weight and sex to estimate the calories each ride burns. It reads your existing workouts so it doesn't save a ride that your Apple Watch or another app has already recorded. When a ride ends, if Apple Health is on under Sync To, Acme Ride saves it to Apple Health as a cycling workout with its distance, calories, and route map, so it appears in the Fitness app and counts toward your Activity rings. You can review or revoke this access anytime in the Health app.

Acme Ride connects over Bluetooth to the sensors you pair: heart rate strap, speed/cadence sensor, and radar (e.g. Garmin Varia). Each paired sensor's Bluetooth identifier is stored on your device so it can reconnect automatically. Sensor data is never shared with anyone else.

Acme Ride doesn't require an account or login. Your ride and location data stay on your device unless you choose to share them, by exporting a GPX file or sending a ride to Strava, with these exceptions. Each one sends only the coordinates described, with no account or identifier attached, and none of the replies are shared with anyone:

- **Place names.** To name a ride after the town it started in, Acme Ride sends the ride's starting point to Apple's map service. A ride that follows a route is named after the route and sends nothing. Turn off Place Names in Settings to stop this.
- **Weather.** To show the weather on the New Ride sheet, Acme Ride sends your current location, or the start of the route you've chosen, to Apple's weather service. During a ride it sends your current location about every 10 minutes. While you ride a route, it also sends points along the route ahead so it can show the wind there and warn you of rain. It stops checking the route ahead while the ride is paused or the app is in the background.
- **Road surfaces.** When you import a route, Acme Ride sends the route's line to the public OpenStreetMap Overpass service (overpass-api.de) to find the surface of the roads along it. Only the planned route is sent, never a ride you've recorded.

**Strava is optional, and you choose what to share.** Acme Ride connects to Strava only if you connect your account in Settings, and it never shares with Strava on its own. A ride goes to Strava only when you turn Strava on in that ride's Sync To section, or send the ride later. Strava starts off, and Acme Ride remembers your last choice. A ride you send includes its GPS track with elevation, heart rate, cadence, and speed, and its title and notes. From Strava, Acme Ride reads your name and profile photo (shown, never stored), your routes, and the segment efforts of rides you've sent. Strava routes you open and segment results are kept on your device for up to 7 days. Acme Ride never sends your Strava data to any other service, including the weather and road surface services above.

Your Strava sign-in is stored in your iPhone's Keychain, on that device only and not in backups. To sign in, stay signed in, and disconnect, Acme Ride sends these requests through a small service at acmeapps.xyz. It adds Acme Ride's Strava app credentials and forwards each request to Strava. It stores nothing and logs no sign-in details. Your rides and routes go directly between your device and Strava. Disconnecting in Settings removes Acme Ride's access, your sign-in, and all Strava routes and segment results from your device. Rides you've already sent stay on Strava until you delete them there, and Strava's handling of them is covered by [Strava's privacy policy](https://www.strava.com/legal/privacy).

Route descriptions are written by Apple Intelligence on your device and never leave it. Acme Ride contains no advertising, analytics, or crash reporting, and we never sell your data or share it with third parties for advertising. You can change location, Bluetooth, motion, or Health permissions anytime in iOS Settings. Deleting the app removes all ride data stored on your device. Workouts already saved to Apple Health stay there until you delete them in the Health app.

Questions about this policy? Email [{{ site.author.email }}](mailto:{{ site.author.email }}).
