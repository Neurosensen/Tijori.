![Tijori, every important paper in the family, safe in one pocket](images/cover.png)

# Tijori

An Android app that keeps a family's important papers together: it scans them, reads them in English and Hindi, reminds you before they expire, and brings them to your next phone, encrypted.

**Designed and built by [T Sai Krishna Murthy](https://www.linkedin.com/in/sai-krishna-810696297), in collaboration with AI.**

[See the full case study](https://neurosensen.github.io/portfolio1/tijori/)

| Home | Reads your papers | Renewals |
|---|---|---|
| ![Home screen with recent documents](images/home.png) | ![A PAN card with its details filled in](images/review.png) | ![Calendar of expiry dates](images/renewals.png) |

| Ready Packs | Hides private numbers | On every phone |
|---|---|---|
| ![A job application pack with a checklist](images/pack.png) | ![A copy of a PAN card with its number and QR code covered](images/redact.png) | ![The encrypted copy in Google Drive](images/cloud.png) |

## What it does

- **Scans** paper with the camera: finds the edges, straightens the page and removes shadows. Also takes photos, PDFs, Word and Excel files, and links.
- **Reads** printed English and Hindi on the phone and suggests the name, category, number and expiry date. Every word on the page can be searched later.
- **Reminds** you before passports, licences, insurance and warranties run out.
- **Packs** the right papers for a college, job, visa or bank application, shows what is missing and sends everything as one PDF.
- **Follows you** to a new phone: sign in with Google, a phone number or an email address, and the documents come back from your own Google Drive.
- **Hides** ID numbers and QR codes for good before you share a copy.

## How it keeps papers private

Every file is encrypted on the phone with AES-256-GCM. The key is locked by a PIN and by the phone's secure hardware. The copy in Google Drive is encrypted before it leaves the phone, with a key that only the owner's password opens. The app can reach Google and nobody else.

Built with Kotlin, Jetpack Compose, Room, SQLCipher, CameraX and ML Kit.

## Good to know

This repository shows the project. The source code is not public.

All documents in the pictures are invented specimens. Tijori is a private organiser and is not connected to any government service.

© 2026 T Sai Krishna Murthy. All rights reserved.
