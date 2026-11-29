---
title: Upload rides to Strava
description: Choose which rides go to Strava, follow an upload, and fix one that didn't go through.
category: Strava
order: 210
---

Acme Ride sends a ride to Strava only when you choose to, one ride at a time. First [connect Strava](/ride/support/connect-strava/).

## When you finish a ride

The ride summary has a **Sync To** section with an **Apple Health** button and, once Strava is connected, a **Strava** button. Tap a button to turn it on or off for this ride, then tap **Finish Ride**.

- **Strava** starts off. Acme Ride remembers your choices for your next ride, so check **Sync To** each time you finish.
- The upload starts when the summary closes and keeps going after that. You don't need to wait for it.

## Send a ride later

Any ride in the **Rides** tab can go to Strava later:

- Open the ride. In **Synced To**, tap the gray **Strava** button. The ride uploads right away.
- Or, in the **Rides** list, swipe right on the ride and tap **Sync**. **Sync** appears for rides that haven't been sent and for uploads that failed.

## What goes to Strava

- Your GPS track, with elevation, heart rate, cadence, and speed.
- The ride's title as the activity name, and its notes as the description.
- The activity type, set to Ride.

Acme Ride doesn't choose who can see the activity or which bike you rode. Set those on Strava. Renaming or deleting the ride in Acme Ride later doesn't change the activity on Strava.

## Follow an upload

Rides upload one at a time. When you're offline or Strava can't be reached, Acme Ride keeps trying, waiting longer between tries, up to every 15 minutes. If you close the app, the upload picks up where it left off the next time you open Acme Ride.

To see how it's going, open **Settings → Strava**. Under **Uploads**, each ride shows **Uploading…**, **Processing on Strava**, or a reason it's waiting.

Once the ride is on Strava, the **Strava** button in the ride's **Synced To** row fills in. Tap it to open the activity in the Strava app, or on strava.com if you don't have the app.

### Status messages

| Message | What it means |
|---|---|
| Offline | Your iPhone has no connection. The upload starts when you're back online. |
| Couldn't reach Strava | Acme Ride will try again shortly. |
| Strava is unavailable | Strava is having trouble. Acme Ride will try again. |
| Strava is busy; trying again later | Strava limits how often apps can upload. Acme Ride waits until the limit resets, at most until the next day. |
| Still processing on Strava | Strava has the file but hasn't finished with it. Acme Ride checks again later. |
| Strava lost the upload; sending it again | Acme Ride sends the ride again by itself. |
| Strava isn't connected | Reconnect in **Settings → Strava**. The ride uploads once you do. |
| Uploads need "Upload your activities" | You turned that permission off. Tap **Reconnect** under **Permissions** in **Settings → Strava** and allow it. |

If Strava turns a ride down, the reason appears in red, with a **Retry** button. You'll find **Retry** in the ride's **Synced To** row and in **Settings → Strava**.

## Rides already on Strava

If Strava already has the ride, for example because the Strava app imported it from Apple Health or a Garmin device sent it, Strava refuses the copy. Acme Ride then links the ride to the existing activity and marks it as synced. A ride is never uploaded twice.

If you delete the activity on Strava, the ride's details say **Deleted on Strava. Tap Strava to upload it again.** Acme Ride can notice this only if you allowed "View data about your private activities".
