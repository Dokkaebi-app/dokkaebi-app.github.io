# Dokkaebi

A private transition tracker for trans women. It runs entirely in your browser.

- **Home:** time since you started, your next dose and what's coming up
- **Timeline:** when changes usually start and reach full effect, all editable
- **Plan:** medications, doses, schedules, blood tests and appointments
- **Journal:** notes and your own measurements
- **Finance:** costs, supply and bitcoin prices from listings you enter yourself (shown when DIY is selected)

## Privacy

There are no accounts, analytics or ads. Entries are saved in your browser's local storage and are never sent anywhere. They aren't encrypted on the device.

The app makes one outside request: opening Finance asks Coinbase's public price endpoint, or CoinGecko's if that fails, for the bitcoin price in your currency. GitHub Pages hosts the files and can see visits.

Clearing your browser data erases your timeline. Use **Customize → Create a token** to back it up or move it to another device.

## Install on iPhone

Open the site in Safari, tap **Share**, then **Add to Home Screen**. Do this before entering anything, because the Home Screen app keeps its own data.

## Run it locally

There's no build step:

```
python3 -m http.server
```

Then open http://localhost:8000.

## Releasing an update

1. Raise `VERSION` in `app.js` and the number in `CACHE` in `sw.js`. They must match.
2. Add an entry for that version at the top of `CHANGES` in `app.js`.

People see every entry added since they last opened the app.

## Not medical advice

Starter timings come from the [WPATH Standards of Care, version 8](https://pmc.ncbi.nlm.nih.gov/articles/PMC9553112/table/t0001). They are broad estimates, not goals. The app records what you take and doesn't suggest doses.

## Credits

Fonts: Figtree, Gabarito, Baloo 2, Nunito, Saira, Saira Condensed and a cut-down, renamed Black Han Sans, under the SIL Open Font License (see `fonts/`).
