# SalonFinderApp

An Android app for keeping track of hair and beauty salons you've visited or want to visit. Save a salon with a photo, rating, review and a pinned map location, then search your list or see everything on a map.

Built as a college project at South East Technological University (SETU) Waterford.

## Features

- **Salon list:** scrollable cards with a live search box that filters as you type.
- **Add and edit salons:** name, description, photo, star rating and written review.
- **Choose a location:** pick the salon's position on a Google Map and the map zoom is remembered.
- **Map of all salons:** every saved salon appears as a marker, and tapping a marker shows its details.
- **Delete salons** from the edit screen.
- **Local storage:** salons are saved to a `salons.json` file on the device, so they're still there when you reopen the app.
- Splash screen on launch.

## Tech stack

- Kotlin, targeting Android 11 (API 30) and up, compiled against API 36
- Model-View-Presenter architecture (`views/` and matching `Presenter` classes)
- Google Maps SDK for Android (`play-services-maps`)
- Gson for JSON persistence
- Picasso for image loading
- Material Components, ViewBinding, Timber for logging

## Project structure

```
app/src/main/java/com/setu/salonfinderapp/
├── main/          # MainApp (application class, holds the salon store)
├── models/        # SalonModel, SalonStore interface, JSON and in-memory stores
├── views/
│   ├── splash/
│   ├── salonlist/ # List, adapter, search
│   ├── salon/     # Add / edit screen
│   ├── editlocation/
│   └── map/       # All-salons map
└── helpers/       # Image and file helpers
```

## Running it

1. Install [Android Studio](https://developer.android.com/studio) and open this folder.
2. Get a [Google Maps API key](https://developers.google.com/maps/documentation/android-sdk/get-api-key) with the Maps SDK for Android enabled.
3. Add the key as a string resource that isn't committed, for example in `app/src/main/res/values/secrets.xml`:

   ```xml
   <resources>
       <string name="MAPS_API_KEY">YOUR_KEY_HERE</string>
   </resources>
   ```

   The manifest reads it as `@string/MAPS_API_KEY`. Add this file to `.gitignore` so the key doesn't get committed.
4. Let Gradle sync, then run the `app` configuration on an emulator or a device running Android 11 or later.

## Possible improvements

- Cloud sync so salons aren't tied to one device
- Sorting by rating or distance
- Unit tests for the stores and presenters
