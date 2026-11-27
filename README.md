# Toca Madera Contests

Staff contest hub: roster, contests (lottery or most entries), entries that also count as jackpot tickets, locked draws, and a public standings view.

Live: https://toca-contests.github.io

- Same live database and manager logins as the Wine Tower (tocamaderawine.github.io). `config.js` holds the database address. Everyone can see standings; only the tower's owner and approved editors can change anything.
- Database rules: the `contests` section of `firebase-rules.json` in the Wine Tower repo (publish them in the Firebase console after changing).
- `logic.js` does the counting and drawing. Tests: `node --test tests/*.test.mjs`. `tests/mock.js` is an in-memory database for trying the page without touching live data.
- Lives at its own address so it installs as its own app on phones, separate from the Wine Tower.
- Sign-in uses the Firebase browser key in `config.js`. That key only works on sites listed in Google Cloud console > APIs & Services > Credentials > Browser key > Website restrictions; `https://toca-contests.github.io/*` is on that list. A new address needs adding there too.
