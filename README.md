# Reference Feedback

Live client voting for music references. Clients scan a QR code, listen to each reference on their phone, rate its **Brand Fit** (1–5) and leave feedback on it. The host screen then shows a spiderweb of the average Brand Fit plus every comment. The average is taken over every voter in the round, and a reference left unrated counts as 0.

## Use

1. Open the published page on your laptop (this is the host screen).
2. Set up one or more **rounds** (tabs on the setup screen), each with its own references and optional audio (mp3 or m4a, max 40 MB per file), then click **Start voting** and show the QR code. Clients scan once.
3. Clients scan, tap to load and play each track, rate its Brand Fit and leave feedback. They can change it until you close voting.
4. Click **Close voting & show the web** to see the result. Copy the SVG or the results and feedback as text.

Votes go directly between the host tab and the phones (peer-to-peer via the free PeerJS broker), so keep the host tab open during the session.

## Cloud-hosted tracks (recommended)

On the setup screen open **Cloud hosting for tracks** and paste a GitHub fine-grained token (this repository only, permission *Contents: Read and write*). Each upload is then committed to the `audio/` folder and served by GitHub Pages, so phones play it instantly with no loading step. The start button waits until each track is live (usually 1 to 2 minutes). The token is kept only in your browser. Files in `audio/` are public, and removing a track in the app does not delete it from the repository.

Without a token, tracks stay in the host browser (IndexedDB) and stream to phones from the host tab when they tap Load track. If an upload fails, that track falls back to this mode.

## Hosting

Static single file, no build step. Enable GitHub Pages (Settings → Pages → deploy from `main`, root).


## Rounds

A session can have up to 6 rounds, each with its own references and spiderweb. Phones show only the current round. When you close a round's voting and click **Start next round**, every connected phone moves on automatically with no rescan. Earlier rounds stay viewable on the results screen, and **All rounds** shows every web side by side with a button to copy all results and feedback.
