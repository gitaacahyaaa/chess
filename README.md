<div align="center">

# ♟️ Chess

### Think ahead. Make your move.

A browser chess game built with plain HTML, CSS and JavaScript. No libraries, no build step.

**[▶ Play it live](https://chess-one-ruby.vercel.app/)**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)

</div>

## ✨ Features

| | Feature | Details |
|---|---|---|
| 🤖 | **Vs computer** | Play White against a minimax opponent, 3 moves deep |
| 👥 | **2 players** | Play together on one device |
| ✅ | **Move validation** | Legal moves only; your king can't be left in check |
| 🏰 | **Special moves** | Castling, en passant and automatic queen promotion |
| 🚨 | **Game states** | Check, checkmate and stalemate detection |
| 💡 | **Helpful UI** | Highlighted moves, last move marker and a red glow on a checked king |
| 📱 | **Responsive** | Works on desktop and mobile |

## 🎮 How to Play

1. Click a piece to select it.
2. Click a highlighted square to move.
3. White moves first. In vs computer mode, the computer plays Black.
4. Press **New game** to restart, or switch modes at any time.

## 🚀 Run Locally

```bash
git clone https://github.com/gitaacahyaaa/chess.git
cd chess
```

Then open `index.html` in any modern browser. No installation needed.

## 🧠 How It Works

| Part | Description |
|---|---|
| **Board** | 8×8 array of pieces, such as `wP` (white pawn) or `bK` (black king) |
| **Move generation** | Pseudo-legal moves, filtered so the mover's king is never attacked |
| **Computer** | Minimax with alpha-beta pruning, material and position scoring, captures searched first |
| **Rendering** | The board is redrawn from the game state after every move |

> [!TIP]
> Change the `DEPTH` constant in `index.html` to set the difficulty. Higher values play stronger but think longer.

## 📁 Project Structure

```text
chess/
├── index.html   # The whole game
└── README.md
```

## 🌱 Ideas for Improvement

- [ ] Choose the promotion piece
- [ ] Move history and undo
- [ ] Draw by repetition and the 50-move rule
- [ ] Selectable difficulty levels
- [ ] Sound effects

## 📄 License

MIT

## 👩‍💻 Author

**Ni Luh Gede Gita Cahya Narayani** · [@gitaacahyaaa](https://github.com/gitaacahyaaa)
