# Reference Feedback

Live client voting for music references. Clients scan a QR code, rate each reference you play (1–5) and leave feedback on it. The host screen then shows a spiderweb of the average ratings plus every comment.

## Use

1. Open the published page on your laptop (this is the host screen).
2. Name the references, click **Start voting** and show the QR code.
3. Clients scan, rate each reference and leave feedback. They can change it until you close voting.
4. Click **Close voting & show the web** to see the result. Copy the SVG or the results and feedback as text.

Votes go straight from the phones to the host tab (peer-to-peer via the free PeerJS broker), so keep the host tab open during the session.

## Hosting

Static single file, no build step. Enable GitHub Pages (Settings → Pages → deploy from `main`, root).
