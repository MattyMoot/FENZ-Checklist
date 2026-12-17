# FENZ Install Checklist – install on your Android phone

## Install it on the phone
Open the URL in Chrome, tap ⋮ → **Add to Home screen / Install app**. It then opens full screen like a normal app and works with no signal.

## Where the data lives
Jobs and photos are stored **on the phone only** (in the browser's storage for that site). Export each job (Share or Download ZIP) to send it on.
Uninstalling the app or clearing Chrome's site data deletes the jobs.

## Changing the checklist
Open `index.html` and edit the `CHECKLIST` block near the top of the script. Each step is one line.
After you upload a change, bump `VERSION` in `sw.js` so phones pick up the new version.
