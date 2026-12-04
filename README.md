# Step Tracker: turn walking minutes into steps

A free web app for counting steps when your phone or watch misses them: walking indoors, on a treadmill, or with your phone on the desk. Count your steps for a couple of minutes once, and from then on log how many minutes you walked: Step Tracker works out the steps from your pace. No sign-up, no ads.

**Use it:** https://manolispapd.github.io/step-tracker/

- Set your pace once: how many steps you take in 2 minutes (slider, lockable).
- Tap **Log time** to pick the minutes (steps are worked out from your pace), or **Log steps** to enter a step count by hand.
- Today's progress ring, today's walks (delete + undo), and the last 7 days.
- Your log stays on your device (browser localStorage); nothing is sent anywhere. Clearing your browsing data (or Safari, after about a week without a visit) deletes it, so use **Backup and restore** now and then to copy it out; paste it back to restore.

Coming next: see [FEATURES.md](FEATURES.md).

Everything is in `index.html`: no build step, no dependencies. Serve it locally (e.g. `npx live-server`) or open it in a browser.

## License

Code: [MIT](LICENSE). The embedded Archivo font is © The Archivo Project Authors, under the SIL Open Font License 1.1.
