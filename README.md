# Up & Down

Track Analyse Improve. A golf shot tracker.

A phone-first golf round logger. Log each hole (tee shot, layups, approach and green misses, chips, pitches, bunker shots, and every putt on a 5 by 5 grid around the hole), then see where shots are dropped, putting tendencies, club up or down advice by conditions, a handicap index chart and a coach report.

## Running it

It's a single static page: `index.html`. Host the folder anywhere that serves static files, for example GitHub Pages (Settings → Pages → deploy from the `main` branch, root folder).

On an iPhone, open the page in Safari and use Share → Add to Home Screen to get it as an app icon.

## Where data is saved

Outside claude.ai the app saves rounds in the browser's local storage on that device only. Rounds don't sync between devices, and clearing Safari's website data deletes them. The CSV download only works inside claude.ai.
