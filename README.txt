Chess Analysis Board - static website

Upload everything in this folder to any static web host (Netlify Drop, GitHub Pages,
Cloudflare Pages, or your own server). It must be served over http(s); opening
index.html straight from your disk will not start the engine.

Contents
- index.html: the page (board, Stockfish lines, human moves by rating, game review)
- engine/: Stockfish.js 18 Lite (GPLv3, https://github.com/nmrugg/stockfish.js)
- lib/chess.js: chess rules (BSD-2, see lib/chess.js-LICENSE.txt)
- data/human-moves.json: moves from 20,058 Lichess games (Kaggle "Chess Game Dataset (Lichess)" by Mitchell J)
- data/openings.json: opening names from lichess-org/chess-openings (CC0)
- data/pieces.json: piece sets Merida (GPLv2+), Chessnut (Apache 2.0), Fantasy and Spatial (MIT); Classic (GPLv2+) is inside index.html
- licenses/stockfish-GPLv3.txt: Stockfish licence. Keep it, and the source link on the page, if you publish the site.
