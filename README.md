# Aangan phone practice

Aangan helps adults over 50 practise everyday phone tasks on a pretend phone screen, so a wrong tap costs nothing. It is inspired by [Nook](https://nook-learn.vercel.app), built by Rinkle Sebastian.

## What it does

- **Setup:** pick English or Hindi, and regular or bigger text.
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

- The voice guide uses the browser's built-in speech. For Hindi, the device needs a Hindi text-to-speech voice installed.
- The practice app ("TryPay"), shop and bank are fictional.
- Hindi text should be reviewed by a native speaker.

## Project files

| File | Purpose |
|---|---|
| `index.html` | The whole app: markup, styles and script |
| `vercel.json` | Static hosting settings |
| `LICENSE` | MIT licence |
