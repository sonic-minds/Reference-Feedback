# Reference Feedback

Live client voting for music references. Clients scan a QR code, listen to each reference on their phone, rate its **Brand Fit** (1–5) and leave feedback on it. The host screen then shows a spiderweb of the average Brand Fit plus every comment.

## Use

1. Open the published page on your laptop (this is the host screen).
2. Name the references, optionally upload an audio file for each (mp3 or m4a, max 40 MB), click **Start voting** and show the QR code.
3. Clients scan, tap to load and play each track, rate its Brand Fit and leave feedback. They can change it until you close voting.
4. Click **Close voting & show the web** to see the result. Copy the SVG or the results and feedback as text.

Votes and audio go directly between the host tab and the phones (peer-to-peer via the free PeerJS broker), so keep the host tab open during the session. Uploaded tracks are stored in the host browser (IndexedDB) and are never uploaded to a server.

## Hosting

Static single file, no build step. Enable GitHub Pages (Settings → Pages → deploy from `main`, root).
