# English Word Lists

Standalone copy of the claude.ai artifact https://claude.ai/artifact/M4gbzi8KQ3Vg2U5a8tmDNv
(list, cards, recite, words, quiz, dictation, speak), kept here so **speak mode can use the microphone**.

Inside claude.ai the page can only reach the mic through the artifact's dictation capability.
Outside it, speak mode falls back to the browser's own speech recognition, which works in
Chrome or Edge on a real origin (`localhost` or https).

## Run

Live: https://savant97.github.io/english-word-lists/ (GitHub Pages, https, so the mic works on phones too).

Locally:

```bash
npx serve .            # or: python -m http.server 8000
```

Open the printed `http://localhost:...` address in Chrome or Edge, choose **speak**, allow the microphone.

Opening `index.html` straight from disk (`file://`) may block the mic; serve it instead.
Phones on the LAN (`http://192.168...`) are not a secure context, so use the Pages link there.

## Source of truth

The artifact is still edited on claude.ai. Before changing this copy, re-download the live
version and diff, so neither side loses edits.
