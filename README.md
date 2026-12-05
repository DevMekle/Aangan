# Aangan phone practice

Aangan helps adults over 50 practise everyday phone tasks on a pretend phone screen, so a wrong tap costs nothing. It is inspired by [Nook](https://nook-learn.vercel.app), built by Rinkle Sebastian.

## What it does

- **Setup:** pick English or Hindi, and regular or bigger text.
- **Tap and speak:** tap the big microphone and ask, for example, “How do I book a cab?”. You can also type. Searches that match no lesson suggest some that exist.
- **Pick an app:** each app has its own lessons and shows your progress.
- **Learn each lesson three ways:** *Try it myself* on a pretend phone (the button to tap glows, with a pointing hand), *Watch first* with a voice, or *Read the steps* for the real phone.
- **Safety checks inside lessons:** most lessons end with a pretend scam to spot.
- **Stay safe:** three short scam courses, a 6-question real-or-fake quiz, and what to do if money is lost (call 1930).
- **Continue where you left off,** and share any lesson with a link.

### Lessons (14)

| App | Lessons |
|---|---|
| Google Pay | Pay at a shop by QR · Send money to someone you know · Recharge your mobile · Check your bank balance |
| WhatsApp | Make a video call · Find an old photo or file · Send a voice message |
| Uber | Book a cab · Check the driver and car · Cancel a ride |
| YONO SBI | Check your balance |
| Google Maps | Find the way |
| Phone basics | What common icons mean · Install an app from the Play Store |

No real money moves. Nothing typed is sent anywhere. Progress and settings stay in the browser's local storage.

### Adding a lesson

Lessons live in the `LESSONS` list in `index.html`. Each lesson has a title, a short scene, words for voice search, “Remember” points, and steps. Each step says what to tell the learner (English and Hindi), draws a pretend screen, and names the button to tap (`hot`), or asks a question (`q`).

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
| `store.png` | Play Store (optional; Aangan's own icon shows until added) |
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
