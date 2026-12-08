# Mahesh & Nikita — Interactive Wedding Invitation

A mobile-first, interactive digital wedding invitation built with vanilla HTML, CSS, and JavaScript, hosted on GitHub Pages.

**Live Invitation Github:** [https://maheshwankhede1999.github.io/MaNik_Invitation_2027/](https://maheshwankhede1999.github.io/MaNik_Invitation_2027/)

**Live Invitation Netlify:** [https://maheshwankhede1999.github.io/MaNik_Invitation_2027/](https://manik-wedding-invitation.netlify.app/)

---

## Event Details

* **Haldi Ceremony:** Wednesday, 10 February 2027 — 06:00 PM onwards
* **The Wedding (Muhurat):** Thursday, 11 February 2027 — 12:30 PM onwards
* **Venue:** Balaji Lawns, Bhusawal, Maharashtra

---

## Features

* **Interactive Glitter Reveal:** Guests can blow into their device microphone (via Web Audio API) or tap anywhere on the screen to disperse the glitter veil and part the stage curtains.
* **Bilingual Support (EN | मराठी):** Instant toggle between English and Marathi with Devanagari typography (`Noto Serif Devanagari`).
* **Tab-Aware Background Music:** Plays background music upon reveal, includes a floating mute/unmute control, and automatically pauses when the browser tab is hidden or the phone is locked.
* **Live Countdown Timer:** Counts down to the wedding muhurat (`11 Feb 2027, 12:30 PM IST`).
* **Themed Event Cards:** Dedicated Haldi (marigold/yellow) and Wedding (royal crimson/gold) sections with falling petal animations and dress code badges.
* **Smart Add to Calendar & Maps:** Generates an `.ics` file for iOS/iPadOS devices, opens Google Calendar for Android/Desktop, and links directly to Google Maps for venue directions.
* **RSVP Form:** Supports logging responses to Google Sheets via Google Apps Script, with an automatic fallback to WhatsApp.
* **Social Share Ready:** Configured with Open Graph and Twitter Card meta tags for rich WhatsApp previews, plus a custom inline SVG `M&N` monogram favicon.

---

## Project Structure

```text
MaNik_Invitation_2027/
├── index.html          # Complete single-file invitation (HTML, CSS, JS)
├── music.mp3           # Background music track (required in root)
├── whatsapp_image.jpg  # 1200x630 preview image for WhatsApp/social shares
└── README.md           # Project documentation
