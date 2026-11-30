# English Word Lists

Standalone copy of the claude.ai artifact https://claude.ai/artifact/M4gbzi8KQ3Vg2U5a8tmDNv
(list, cards, recite, words, quiz, dictation, speak), kept here so **speak mode can use the microphone**.

Inside claude.ai the page can only reach the mic through the artifact's dictation capability.
Outside it, speak mode falls back to the browser's own speech recognition, which works in
Chrome or Edge on a real origin (`localhost` or https).

## Run

```bash
npx serve .            # or: python -m http.server 8000
```

Open the printed `http://localhost:...` address in Chrome or Edge, choose **speak**, allow the microphone.

Opening `index.html` straight from disk (`file://`) may block the mic; serve it instead.
Phones on the LAN (`http://192.168...`) are not a secure context, so the mic stays blocked there.

## Source of truth

The artifact is still edited on claude.ai. Before changing this copy, re-download the live
version and diff, so neither side loses edits.
