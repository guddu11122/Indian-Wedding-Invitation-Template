<div align="center">

# 🪔 Indian Wedding Digital Invitation Template 💍
### ✨ शुभ विवाह निमंत्रण — Bilingual (Hindi & English) Interactive E-Card ✨

[![Live Demo](https://img.shields.io/badge/💌_Live_Demo-Open_Invitation-7a1f2b?style=for-the-badge)](https://guddu11122.github.io/Indian-Wedding-Invitation-Template/)
[![Bilingual](https://img.shields.io/badge/🌐_Language-Hindi_%26_English-b8862c?style=for-the-badge)](#readme)
[![Zero Dependencies](https://img.shields.io/badge/⚡_Stack-Zero_Dependencies-2e7d32?style=for-the-badge)](#readme)
[![Mobile First](https://img.shields.io/badge/📱_UI-Liquid_Glass_%26_Mobile--First-c2185b?style=for-the-badge)](#readme)
[![Deploy Ready](https://img.shields.io/badge/🚀_Deploy-Vercel_%7C_GitHub_Pages-1f2328?style=for-the-badge)](#-deployment)

An interactive, bilingual (**Hindi & English**) Indian wedding digital invitation built as a zero-dependency, single-page web experience (`index.html`). Designed with a royal **ivory, maroon, and antique-gold** aesthetic, liquid-glass cards, a wax-sealed envelope intro, a scratch-to-reveal date card, an interactive family photo album, ceremony flip cards, live countdown, and one-tap WhatsApp RSVP. 🎊

🔗 **[View Live Demo](https://guddu11122.github.io/Indian-Wedding-Invitation-Template/)**

</div>

> [!NOTE]
> 🔒 **Privacy & Template Notice:** All personal names, dates, phone numbers, Google Maps links, and private photos have been replaced with generic demo placeholders so you can safely customize and publish your own invitation.

---

## 📸 Screenshots

| 💌 Sealed Envelope | 💑 Couple & Parents | 🖼️ Family Photo Stack | 🎉 Celebrations Schedule |
| :---: | :---: | :---: | :---: |
| ![Sealed Envelope](screenshots/01-envelope.png) | ![Couple & Parents](screenshots/02-couple.png) | ![Family Photo Stack](screenshots/03-photos.png) | ![Celebrations Schedule](screenshots/04-celebrations.png) |

---

## ✨ Features

- 💌 **Wax-Sealed Envelope Intro:** Tap the monogram wax seal to unseal the flap, then pull up (or tap) the peeking card to reveal the invitation with falling gold/rose petals and a synthesized welcome chime (Web Audio API).
- 📖 **9 Snap-Scrolling Booklet Cards:** Full-screen portrait experience on mobile and centered framed card on desktop, complete with keyboard navigation (`ArrowUp`/`ArrowDown`) and a floating **Help** quick-jump button:
  1. 🪔 **Shri Ganesh Invocation** — Ganesha artwork, animated flickering diyas, and Hindi shloka.
  2. 💑 **The Couple** — Scalloped gold arch with couple names in English & Hindi plus parents' glass cards.
  3. 📸 **Family Photo Album** — Fanned Polaroid stack that opens into a 2-column masonry album and swipeable lightbox viewer *(displays 8 styled placeholder frames automatically until you add photos)*.
  4. 🙏 **Family Welcome** — *Awaiting Your Gracious Presence* (`स्वागतोत्सुक`) and *Humbly Yours* (`विनीत`) cards.
  5. 🪙 **Save the Date** — Interactive HTML5 canvas scratch-to-reveal card, live countdown timer, and Google Calendar link.
  6. 🎊 **The Celebrations** — Flippable ceremony cards (💛 *Haldi*, 💚 *Mehendi*, 🪷 *Matri Pujan*, 🧡 *Shubh Vivah*, 🕊️ *Vidai*) revealing dress codes and notes.
  7. 🏰 **The Venue** — Custom inline SVG palace illustration, venue card, and Google Maps directions button.
  8. 📞 **Contacts & WhatsApp RSVP** — Family contact cards with one-tap Call & WhatsApp buttons plus a pre-filled WhatsApp RSVP composer.
  9. 🌸 **Closing Blessings** — Traditional Sanskrit mangal shloka and an *Open the envelope again* replay button.
- ⚡ **Zero Build Step:** Pure HTML, CSS, and vanilla JavaScript — ready to deploy straight to **GitHub Pages**, **Vercel**, or **Netlify**.

---

## 📁 Project Structure

```text
.
├── 📄 index.html             # Complete invitation markup, styles, config & interactive scripts
├── 📖 README.md              # Documentation & setup guide
├── 🖼️ photos/                # Drop your family/engagement photos here
│   └── 📄 README.md
├── 📸 screenshots/           # Preview screenshots displayed in this README
├── 🪔 ganesh.webp            # Ganesha illustration
├── 💛 haldi.webp             # Haldi ceremony artwork
├── 💚 mehendi.webp           # Mehendi ceremony artwork
├── 🪷 pujan.webp             # Matri Pujan kalash artwork
├── 🧡 vivah.webp             # Shubh Vivah artwork
├── 🕊️ vidai.webp             # Vidai artwork
├── 🎨 favicon.svg            # Monogram SVG favicon
├── 🎨 favicon.ico            # 48x48 favicon
├── 📱 apple-touch-icon.png   # 180x180 touch icon
├── 🪪 og-image.jpg           # 1200x630 social preview image
└── ⚙️ vercel.json            # Vercel headers and caching configuration
```

---

## 🚀 Quick Start & Local Preview

Clone or download this repository and start any static HTTP server from the project root:

```bash
# 🐍 Python 3
python -m http.server 8080
```

Then open **`http://localhost:8080`** in your browser! 🌐

---

## 🛠️ How to Customize

### 1️⃣ Edit Wedding Details (`index.html`)

Open [`index.html`](index.html) and scroll to the `CUSTOMIZE YOUR INVITATION HERE` block inside `<script>` (around line 570):

- 💍 **`INVITE`**: Update `groom` / `bride` names (English & Hindi), `parents`, `initials` (wax seal), `envelopeDate`, `date` (display strings, `iso` timestamp for the live countdown, and UTC strings for Google Calendar), `venue` (`name`, `address`, `mapUrl`), `closingFamily`, and `rsvpPhone` (country code + digits without `+`).
- 🎉 **`EVENTS`**: Customize ceremony dates, days, titles, dress codes, color swatches, and notes.
- 📞 **`PEOPLE`**: Update family contact names, relations, and phone numbers.
- 👨‍👩‍👧‍👦 **`AWAITING` / `AWAITING_LITTLE` / `HUMBLY`**: Update the family member lists shown on the Family slide.

### 2️⃣ Add Your Family Photos (`photos/`)

The photo gallery works out of the box with **8 placeholder cards** while `PHOTOS` is empty (`[]`). To add your own photos:

1. Copy your images (`.webp`, `.jpg`, or `.png`) into the [`photos/`](photos/) folder (e.g., `photos/1.webp`, `photos/2.webp`).
2. Add their paths (and optional `w`, `h`, and `cap` captions) to the `PHOTOS` array in [`index.html`](index.html):

```js
const PHOTOS = [
  { src: 'photos/1.webp', w: 800, h: 1200, cap: 'Engagement ceremony' },
  { src: 'photos/2.webp', cap: 'With grandparents' }
];
```

> [!TIP]
> `w` and `h` are optional; if omitted, the browser determines image dimensions automatically. Including `w` and `h` prevents layout shift while images load.

### 3️⃣ Update SEO & Social Share Metadata

Before sharing your invitation link on WhatsApp or social media:

- 🏷️ Update the `<title>` and `<meta>` tags (`description`, `og:*`, `twitter:*`) at the top of [`index.html`](index.html) with your couple names, date, and venue.
- 🎨 Replace [`og-image.jpg`](og-image.jpg) (1200x630), [`favicon.svg`](favicon.svg), [`favicon.ico`](favicon.ico), and [`apple-touch-icon.png`](apple-touch-icon.png) with your own couple monogram and card preview.

---

## 🌐 Deployment

### ▲ Vercel (Recommended)

A [`vercel.json`](vercel.json) file is already included with security headers and static image cache rules (`Cache-Control` for `.webp`, `.jpg`, `.png`, `.svg`, `.ico`).

1. Push this repository to GitHub.
2. Import the repository in [Vercel](https://vercel.com/) with framework preset set to **Other** (no build command or output directory needed).
3. Click **Deploy** 🚀

### 📄 GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages** in your repository.
3. Under **Build and deployment**, select **Deploy from a branch**, pick `main` and `/ (root)`, and click **Save**.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/` within a minute or two! All assets in [`index.html`](index.html) use relative paths so it works on project subpaths out of the box *(for WhatsApp/social preview thumbnails, you may optionally set `og:image` and `twitter:image` to your full `https://...` URL)*.

---

## 📜 License

Free to use, customize, and share for your personal wedding invitations. Made with ❤️ for celebrations! ✨
