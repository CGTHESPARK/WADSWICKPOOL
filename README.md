# Wadswick Pool

American 8-ball scoreboard, tournaments, leaderboard and rules for wadswickpool.co.uk. A Wadswick Padel page.

The whole site is `index.html`. It runs in a phone browser with nothing to install.
Scores, the leaderboard and tournaments are saved in a Supabase database, so every phone sees the same results.
If a phone has no signal, results wait on that phone and upload when it is back online.

The page only calls four database functions, and each one checks a key that the phone works out from
the site password. The database setup script holds that key, so it is kept out of this repository.

The page opens with a password screen. The password is not stored in this repository,
only a scrambled check value. It keeps casual visitors out and is not strong security.

Served by GitHub Pages from the `main` branch. `CNAME` holds the custom domain.

`jspdf.umd.min.js` is the jsPDF library (MIT licence), used by the Export PDF buttons.
