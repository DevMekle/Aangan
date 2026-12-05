# Aangan phone practice

Aangan helps adults over 50 practise everyday phone tasks on a pretend phone screen, so a wrong tap costs nothing. It is inspired by [Nook](https://nook-learn.vercel.app), built by Rinkle Sebastian.

## What it does

- **Setup:** pick English or Hindi, and regular or bigger text.
- **Tap and speak:** tap the big microphone and ask, for example, “How do I pay at a shop?”. You can also type. Searches that match no lesson suggest the ones that exist.
- **Continue where you left off:** the home screen remembers your last practice step.
- **Lesson: pay at a shop by QR code.** Learn it three ways:
  - *Try it myself:* 12 guided steps on a practice phone, with the next button glowing.
  - *Watch first:* the steps play by themselves with a voice.
  - *Read the steps:* a plain list for the real app, with a read-aloud button.
- **Safety checks inside the lesson:** match the shop's name, then decline a fake "enter your PIN to receive money" request.
- **Stay safe:** three short scam courses, a 6-question real-or-fake quiz, and what to do if money is lost (call 1930).
- **Help:** switch language, text size and voice, plus common questions.

No real money moves. Nothing typed is sent anywhere. Progress and settings stay in the browser's local storage.

## Run it locally

It is a single static file with no build step.

```bash
npx serve .
```

Or open `index.html` directly in Chrome.

## Deploy to Vercel

```bash
npx vercel --prod
```

Or import this repository at vercel.com/new. No framework or build command is needed.

## Notes

- Tap and speak uses the browser's speech recognition. It works in Google Chrome (Android and desktop) after the visitor allows the microphone; other browsers show a message and the visitor can type instead.
- The voice guide uses the browser's built-in speech. For Hindi, the device needs a Hindi text-to-speech voice installed.
- The shop, bank account and practice screens are pretend.
- Hindi text should be reviewed by a native speaker.

## App logos

The logo images sit next to `index.html`. They are trademarks of their owners; check each company's brand guidelines before publishing.

| File | App |
|---|---|
| `pay.png` | Google Pay (QR lesson) |
| `chat.png` | WhatsApp |
| `ride.png` | Uber |
| `rapido.png` | Rapido |
| `maps.png` | Google Maps |
| `bank.png` | YONO SBI |

To change one, replace the image (square PNG, 256 × 256) and update its `name` in `const APPS=` near the top of the script in `index.html`. If an image is missing, Aangan shows its own simple icon.

## Project files

| File | Purpose |
|---|---|
| `index.html` | The whole app: markup, styles and script |
| `*.png` | App logos |
| `vercel.json` | Static hosting settings |
| `LICENSE` | MIT licence |
