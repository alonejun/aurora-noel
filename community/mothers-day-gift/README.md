# Mother's Day Gift

<p align="center">
  <a href="https://happymothersday16.netlify.app/" target="_blank">
    <img src="https://img.shields.io/badge/Open%20the%20Website-happymothersday16.netlify.app-ff69b4?style=for-the-badge" alt="Open the Mother's Day website">
  </a>
</p>

<p align="center">
  A heartfelt, interactive Mother's Day website made with love, animations, and tiny moments of joy.
</p>

<p align="center">
  <a href="https://happymothersday16.netlify.app/">Live Website</a>
  |
  <a href="#features">Features</a>
  |
  <a href="#run-locally">Run Locally</a>
  |
  <a href="#deployment">Deployment</a>
</p>

## About

This project is a personalized Mother's Day tribute built as a single-page web experience. It is designed to feel like a digital gift: soft, emotional, playful, and easy to explore on both phone and desktop.

The website includes a warm welcome screen, an interactive letter, reasons of love, a memory timeline, a virtual flower garden, wish balloons, a hug button, and a celebration finale.

Visit it here:

[https://happymothersday16.netlify.app/](https://happymothersday16.netlify.app/)

## Features

- Animated hero section with a typewriter-style Mother's Day greeting.
- Floating hearts and falling petals for a gentle festive background.
- Interactive envelope that opens to reveal a personal letter.
- Flip cards for "Reasons I Love You".
- Scroll-animated memory timeline.
- Tap-to-plant virtual flower garden.
- Wish balloons that reveal sweet messages.
- "Send a Hug" button with haptic feedback on supported mobile devices.
- Confetti-filled grand finale celebration.
- Fully responsive layout for mobile, tablet, and desktop screens.

## Preview

The live version is hosted on Netlify:

[Launch the Website](https://happymothersday16.netlify.app/)

## Built With

- HTML5
- CSS3
- Vanilla JavaScript
- Google Fonts
- Netlify

This project does not use any external JavaScript framework. Everything is built with simple, lightweight frontend code.

## Project Structure

```text
mothers-day-gift/
|-- index.html
|-- style.css
|-- script.js
|-- README.md
|-- CONTRIBUTING.md
`-- LICENSE
```

## Run Locally

Clone the repository:

```bash
git clone https://github.com/purvdoesmagic/mothers-day-gift.git
```

Move into the project folder:

```bash
cd mothers-day-gift
```

Start a local development server:

```bash
npx serve .
```

Or use Python:

```bash
python -m http.server 3000
```

Open the site in your browser:

```text
http://localhost:3000
```

## Deployment

The website is deployed on Netlify:

```text
https://happymothersday16.netlify.app/
```

Because this is a static website, it can be deployed by publishing the project folder directly to Netlify. No backend server or build step is required.

## Design Notes

The experience was designed to feel personal rather than like a regular landing page. The interactions are small and emotional: opening a letter, planting flowers, popping wishes, sending hugs, and ending with a celebration.

The site also uses responsive spacing, mobile-friendly touch interactions, and optional vibration feedback through `navigator.vibrate()` where supported.

## Author

Created with love by Purv Doshi.

---

Made as a small digital gift for the most important person: Mom.
