# Phone → PC

**Open the site: https://caloug.github.io/phone-to-pc/**

One static page (`index.html`) that sends files from your phone to your computer, directly between the two devices (WebRTC via PeerJS).
No files are stored anywhere. Works on GitHub Pages.

Use: open the site on the computer, tap "I'm on the computer", then on the phone scan the QR code (or tap "send" and type the 5-letter code) and pick your videos.

Publish with GitHub Pages: repo > Settings > Pages > Source "Deploy from a branch" > `main` / root > Save. The link is `https://caloug.github.io/<repo>/`.

Notes: keep both pages open during the transfer. Big files are held in memory on the computer, so 1 GB+ may fail; for those use a cable. The PeerJS public server only helps the two devices find each other.
