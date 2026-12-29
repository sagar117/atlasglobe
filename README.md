# LifeAtlas Web

A mobile-friendly, browser-only travel film maker. Select up to 24 photos and the page reads JPEG date and GPS metadata locally, groups nearby photos into route stops, and exports a short globe film as MP4 or WebM depending on browser support.

Photos and generated videos stay on the device. The app has no account, analytics, photo upload, or server-side processing.

## Run locally

Open `dist/index.html` in a browser, or serve the `dist` directory over HTTP:

```sh
python3 -m http.server 4173 --directory dist
```

## Deploy on Netlify

The repository root is configured by `netlify.toml` to publish `dist`. Connect the repository to Netlify with the default build command left empty.

## Browser notes

JPEG files provide the most reliable GPS and capture-date metadata. HEIC decoding depends on the browser. PNG and photos without GPS can still appear in the film but do not add a geotagged route pin. Video encoding is provided by the browser's MediaRecorder API and may be unavailable in some browser versions.

The globe texture is NASA Blue Marble Next Generation imagery, bundled as `dist/Earth.jpg`.
