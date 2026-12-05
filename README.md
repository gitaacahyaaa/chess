# ♟ Chess

A simple chess game that runs in the browser, built with plain HTML, CSS, and JavaScript. No libraries, no build step.

**[▶ Play it live](https://chess-one-ruby.vercel.app)**

## Features

- **Two modes:** play White against the computer, or 2 players on one device
- **Computer opponent:** minimax search with alpha-beta pruning, 3 moves deep
- **Full move validation:** every piece moves legally, and you can't leave your king in check
- **Special moves:** castling, en passant, and automatic queen promotion
- **Game states:** check, checkmate, and stalemate detection
- **Helpful UI:** legal moves are highlighted, the last move is marked, and the king glows red when in check
- **Responsive:** works on desktop and mobile

## How to play

1. Click a piece to select it.
2. Click one of the highlighted squares to move.
3. White moves first. In *Vs computer* mode the computer plays Black.
4. Press **New game** to restart, or switch modes at any time.

## Run locally

Clone the repository and open `index.html` in any modern browser. No installation needed.

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
# then open index.html in your browser
```

## How it works

| Part | Description |
| --- | --- |
| Board | 8×8 array of pieces such as `wP` (white pawn) or `bK` (black king) |
| Move generation | Pseudo-legal moves per piece, then filtered so the mover's king is never attacked |
| Computer | Minimax with alpha-beta pruning, material and position scoring, captures searched first |
| Rendering | The board is redrawn from the game state after every move |

The difficulty can be changed with the `DEPTH` constant in `index.html`. A higher value plays stronger but thinks longer.

## Project structure

```
.
├── index.html   # the whole game (HTML, CSS, and JavaScript)
└── README.md
```

## Ideas for improvement

- Choose the promotion piece instead of always getting a queen
- Move history and undo
- Draw by repetition and the 50-move rule
- Selectable difficulty levels
- Sound effects

## License

MIT
