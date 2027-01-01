# Smooth — Bikram Sambat Fork

A fork of [Smooth](https://github.com/fursonek/smooth) for Windows 11 with the **Nepali Bikram Sambat calendar** added. Everything else is unchanged from upstream.

![Bikram Sambat as the main calendar](https://github.com/user-attachments/assets/5fe4fd4a-b1a0-4e4c-8a6d-24d20084a18f)

*Bikram Sambat as the main calendar — here, Baisakh 2083.*

![Gregorian month with Bikram Sambat as second calendar](https://github.com/user-attachments/assets/9f02974a-876a-4732-8a02-20158f107280)

*Bikram Sambat days shown under the Gregorian month as the second calendar.*

![Settings General with Bikram Sambat calendar selected](https://github.com/user-attachments/assets/011b2011-df49-45ee-b16a-1e45528bba6a)

*Settings → General → Calendar → Bikram Sambat calendar.*

## What's added

- **Bikram Sambat calendar (BS 1975–2100, AD 1918–2044)** alongside Gregorian, Persian, Islamic and Hebrew — usable as the main calendar (its months are laid out in the calendar panel) or as the second calendar below the Gregorian month.
- Windows' calendar library has no Bikram Sambat, so the dates are calculated in the app from the published Nepali month-length tables, cross-checked against the official 2082 and 2083 calendars.
- Month names are in English (Baisakh, Jestha, Ashadh, Shrawan, Bhadra, Ashwin, Kartik, Mangsir, Poush, Magh, Falgun, Chaitra); the settings label is translated into all of Smooth's languages.
- Dates outside BS 1975–2100 fall back to the Gregorian display.

## Download and use

1. Download `smooth.exe` from the [latest release](https://github.com/himanchaladhk/smooth-bs/releases/latest).
2. Run it: `smooth.exe --try` beside the normal taskbar, `smooth.exe` for the real thing, or `smooth.exe --install` to install it with a shortcut.
3. Under **Settings → General**, set **Calendar** (or **Second calendar**) to *Bikram Sambat calendar*.

The file is not signed, so Windows may warn the first time you run it.

## Updates

New releases are published to this fork automatically after each upstream Smooth release: a scheduled workflow applies the Bikram Sambat patch to the new upstream code, runs the full test suite, builds, and publishes the release here. Copies of this fork check this repository for updates, so they update in place through Smooth's built-in updater.

## Building from source

Clone this fork, check out the `bs-release` branch, install [Rust](https://rustup.rs) and the Visual Studio C++ build tools, then run `cargo build --release`. The exe is in `target\release`.

## Credits

Fork of [fursonek/smooth](https://github.com/fursonek/smooth); the calendar addition is also proposed upstream in [pull request #2392](https://github.com/fursonek/smooth/pull/2392). Smooth is free software under the [GNU GPL, version 3](LICENSE).
