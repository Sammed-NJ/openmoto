# OpenMoto

Riding companion for Android: records your rides, keeps your garage, and shows live data from your motorcycle over Bluetooth. Bike support starts with one model and grows.

**Download:** [sammed-nj.github.io/openmoto](https://sammed-nj.github.io/openmoto/), or [OpenMoto.apk from the latest release](https://github.com/Sammed-NJ/openmoto/releases/latest/download/OpenMoto.apk). Free, no account, Android 12 or newer.

<p>
  <img src="img/home.webp" width="200" alt="Home: live readings, 3D bike and quick actions">
  <img src="img/ride.webp" width="200" alt="Ride: speed, distance and time while recording">
  <img src="img/notifications.webp" width="200" alt="Ride notification with live speed, pause and end">
  <img src="img/ride-detail.webp" width="200" alt="Ride detail: route preview and stats">
</p>

## What it does

- **Live data** from the bike over Bluetooth, every reading labelled with where it came from (bike, phone GPS or phone).
- **Every ride recorded** in the background, with pause, resume and a live notification.
- **SOS** sends your location by SMS to your own contacts, after a crash countdown or when you hold the button, in your own words. WhatsApp, Telegram, Signal or another messenger opens with it ready to send. Crash alert is a best-effort helper, not a certified detector.
- **Calls during a ride**: answer or decline with one big button, optional auto-reply.
- **Map and parking**: save where you parked; navigation opens in your maps app.
- **Your garage**: service log, documents, petrol price, ride history and achievements.
- **Made to your taste**: pick your bike type and paint for the 3D bike, and a style for the whole app.

<p>
  <img src="img/call.webp" width="200" alt="Incoming call bar during a ride">
  <img src="img/safety.webp" width="200" alt="Safety settings: crash alert and SOS contacts">
  <img src="img/garage.webp" width="200" alt="Garage with service and documents">
  <img src="img/look.webp" width="200" alt="Bike type and paint picker">
</p>

## Make it yours

Choose a bike type (street, sport, adventure, cruiser, scooter and more) and a paint colour, and the 3D bike in the app matches. Pick an app style that feels like home on your phone.

<img src="img/bike-kinds.webp" alt="Bike types the 3D bike can take">

<p>
  <img src="img/style-pixel.webp" width="200" alt="Pixel style">
  <img src="img/style-apple.webp" width="200" alt="Apple style">
  <img src="img/style-samsung.webp" width="200" alt="Samsung style">
  <img src="img/style-xiaomi.webp" width="200" alt="Xiaomi style">
</p>

## Install

1. Open [the download page](https://sammed-nj.github.io/openmoto/) on your phone and tap **Download OpenMoto**.
2. Open the downloaded `OpenMoto.apk`. If Android asks, allow your browser to install apps.
3. New versions install over the old one and keep your data. The app checks every few hours (or tap Check for updates in About) and tells you when one is out.

## Privacy

No account, no ads, no tracking. Rides, routes, parking and garage stay on your phone. The app only goes online for map tiles, bike lookups, the daily update check and the petrol price when you tap Get price. Your location leaves the phone only in an SOS: a text to your own contacts, and a messenger message only when you tap Send there.

## About

This repository holds the download page and the app's releases. The app's source code is not public. Built by [Sammed-NJ](https://github.com/Sammed-NJ) in Kotlin and Jetpack Compose, with AI coding tools.

**Report a problem:** [open an issue](https://github.com/Sammed-NJ/openmoto/issues/new?template=ride-report.md). Issues are public, so leave out your location and number plate.

OpenMoto is an independent app, not made by or affiliated with any motorcycle maker. Free to use, all rights reserved: see [LICENSE](LICENSE).
