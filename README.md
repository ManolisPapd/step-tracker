# Indoor Steps

A tiny single-file web app for logging indoor walking when a watch doesn't count steps accurately at home.

**Use it:** https://manolispapd.github.io/step-tracker/

- Set your pace once: how many steps you take in 2 minutes (slider, lockable).
- Tap **Log time** to pick the minutes (steps are worked out from your pace), or **Log steps** to enter a step count by hand.
- Today's progress ring, today's walks (delete + undo), and the last 7 days.
- Your log stays on your device (browser localStorage); nothing is sent anywhere. Clearing your browsing data (or Safari, after about a week without a visit) deletes it, so use **Backup and restore** now and then to copy it out; paste it back to restore.

Everything is in `index.html`: no build step, no dependencies. Serve it locally (e.g. `npx live-server`) or open it in a browser.

## License

Code: [MIT](LICENSE). The embedded Archivo font is © The Archivo Project Authors, under the SIL Open Font License 1.1.
