# Open Systems Atlas

An offline-friendly reference directory for desktop, server, and mobile operating
systems, with search and family filters. The curated catalogue is bundled with
the app, so browsing it does not require an internet connection.

This is an informational guide, not an installer or emulator. It does not
include operating-system images or install or run operating systems. Links to
official project sites require internet access, and compatibility/support
details can change over time. Android Studio is listed separately as a
development tool; check its official documentation for requirements for each
release.

## Build

```sh
npm ci
npm run build
```

The build copies the offline page and `os-catalog.json` into `www/` for the
Capacitor Android application. The catalog is bundled as an app asset and
requires no external-storage permission. Imported records are displayed as
user-supplied reference data; their compatibility metadata is not verified.
