# Photo Geotag: Add GPS Location to Photos from Your Camera on iPhone and Mac

Photo Geotag fills in the missing location on camera photos, scans and saved images by using the geotagged iPhone shots you took around the same time. It is for photographers who carry a Canon, Nikon, Sony, Fujifilm or other camera without GPS alongside their iPhone and want their pictures back on the map in Apple Photos. It runs on iPhone, iPad and Mac.

**[Download on the App Store](https://apps.apple.com/app/id6799904905)** · **[Visit photogeotag.app](https://photogeotag.app)**

<img src="https://photogeotag.app/wp-content/themes/photogeotag/assets/img/og-image.png" alt="Photo Geotag app proposing a map location for camera photos that have no GPS data" width="720">

## What it does

Most dedicated cameras record when a photo was taken but not where. Your iPhone, if it was in your pocket, knows both. Sort a day's photos by time and every camera shot without a location sits between iPhone photos that have one. Photo Geotag calls those neighbours anchors and uses them as evidence.

Untagged photos that share the same pair of anchors, come from the same camera and fall within a short stretch of time are grouped together, so a morning at a market is one decision instead of forty. Each group gets a proposed place on the map and a confidence level:

- **Certain (green):** taken within seconds of an anchor, or both anchors are at the same spot.
- **Likely (amber):** the anchors are close together at a walkable pace.
- **Uncertain:** a flight, a long gap or anchors far apart. Here the app shows the route and the facts, but draws no pin.

You confirm what looks right, drag a pin yourself if you know better, or skip a group for later. Nothing is written to your library until you press Apply, and every change is recorded first so it can be undone, even after you quit the app.

Camera clocks are often wrong, set to home time while travelling or drifting over months. Photo Geotag detects the offset by comparing your camera's shooting pattern with your phone's, shows it on a live map preview so you can check it, and applies the correction once per camera.

## Features

- **Grouped review.** Untagged photos between the same anchors are handled as one moment.
- **Colour-coded confidence.** Green for certain, amber for likely, and no pin at all when the evidence is weak.
- **Bulk accept.** Place photos taken within seconds of a geotagged shot in one tap, then review the rest.
- **Camera clock correction.** Finds a wrong or drifting clock and lets you confirm the offset on a map, per camera body.
- **Works with real cameras.** Canon, Nikon, Sony, Fujifilm, OM System and Panasonic, in RAW or JPEG, plus anything else you import into Photos.
- **Undo that survives quitting.** Every write is journalled before it happens, so one tap restores each photo exactly. Photos you have edited since are skipped rather than overwritten.
- **GPX export.** Save confirmed locations as a GPX file for Lightroom, exiftool or another geotagging tool, and leave your library untouched.
- **Pixels never touched.** The app sets the same location field the Photos app edits when you place a photo on the map.

## Who it's for

- **Travel photographers** shooting with a mirrorless camera or DSLR alongside an iPhone.
- **Anyone importing old camera photos** who wants them to show up on the map in Apple Photos.
- **People with scans and saved images** that sit next to geotagged iPhone shots in their timeline.
- **Lightroom and exiftool users** who want a GPX track without running a GPS logger all day.

More on camera workflows is on the [geotagging camera photos from your iPhone](https://photogeotag.app/cameras) page.

## How to add GPS location to camera photos on iPhone

1. Shoot with your camera and take a few photos on your iPhone along the way, with location enabled.
2. Import the camera photos into Apple Photos as you normally would.
3. Open Photo Geotag and give it full access to your library, so it can read the complete timeline around each photo.
4. If your camera's clock was off, check the detected offset on the map preview and confirm it.
5. Accept the certain groups in bulk, then review the remaining groups one by one: confirm, adjust the pin, or skip.
6. Press Apply to write the locations. Use Undo at any time if something needs to change.

The [step-by-step explanation of how Photo Geotag places a photo](https://photogeotag.app/how-it-works) covers anchors, groups and confidence in detail.

## Privacy

From the App Store listing and the [Photo Geotag privacy page](https://photogeotag.app/privacy):

- Scanning, inference and clock matching all run on your device.
- There is no account, no cloud processing and no uploads.
- The index the app builds is a small local database you can inspect and delete in Settings.

## Requirements

- iOS 18, iPadOS 18 or macOS 15 or later. One purchase covers iPhone, iPad and Mac.
- Full photo library access, because partial access leaves gaps in the timeline.
- Free to download, with optional in-app purchases. The free version adds up to 50 confirmed locations a day with every feature included; Unlimited is a yearly subscription or a one-time purchase. The Family Pass unlocks the developer's photo apps together through Family Sharing.

## FAQ

### Does Photo Geotag change my original photos?

It sets only the location on the library item, through Apple's Photos framework. The image itself is never altered, and Undo restores exactly what was there before.

### What if the app guesses wrong?

It never places a photo silently. Every location is proposed with its evidence, weak evidence gets no pin, and confirmed placements can be undone.

### My camera clock was wrong. Can it still work?

Yes. The app expects wrong clocks, detects the offset from your shooting pattern and lets you check it on a map before using it.

### Does it work with RAW files?

Yes. Any camera whose photos end up in Apple Photos is supported, including Canon CR3, Nikon NEF, Sony ARW and Fujifilm RAF, as well as JPEGs.

### Can I export locations instead of writing them to Photos?

Yes. Export confirmed placements as a GPX track and use it in the geotagging tool you prefer.

### Is there an Android version?

No. Photo Geotag is for iPhone, iPad and Mac.

Read more in the [Photo Geotag FAQ](https://photogeotag.app/faq).

## Get Photo Geotag

- [Photo Geotag: Add GPS Location on the App Store](https://apps.apple.com/app/id6799904905)
- [photogeotag.app, the official site](https://photogeotag.app)
- [Photo Geotag support](https://photogeotag.app/support)

## More apps by Sandro Gumz

[All apps](../)

- [Copyrighted](../copyrighted/): writes your name and copyright into photo metadata.
- [Raw To HEIC](../raw-to-heic/): converts RAW photos to compact HEIC inside Apple Photos.
- [Filters](../filters/): finds photos in your library by colour, busyness and subject.
