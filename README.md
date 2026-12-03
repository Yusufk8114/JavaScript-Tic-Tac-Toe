# JavaScript-Tic-Tac-Toe
# ❌⭕ Tic Tac Toe

A simple two-player Tic Tac Toe game built with **HTML, CSS, and JavaScript**. This was my first mini project, made to practice DOM manipulation, event handling, and basic game logic.


## 🎮 How to Play

1. Player **O** always goes first, then players alternate with **X**.
2. Click an empty box to place your mark.
3. Get three of your marks in a row (horizontal, vertical, or diagonal) to win.
4. If all 9 boxes are filled with no winner, the game is a draw.
5. Use **Reset Game** to restart anytime, or **New Game** after a game ends.

## 🛠️ Built With

- **HTML5**: page structure
- **CSS3**: styling with Flexbox and responsive units
- **JavaScript**: game logic and DOM manipulation

## 📁 Project Structure

```
tic-tac-toe/
├── index.html   # Page structure
├── style.css    # Styling and layout
├── app.js       # Game logic
└── README.md
```

## 🧠 How It Works

- The board is nine `<button>` elements. A click handler places `O` or `X` based on a `turnO` boolean flag.
- `winPatterns` stores the 8 winning index combinations. After every move, `checkWinner()` compares the three boxes in each pattern.
- A `count` variable tracks the number of moves. If it reaches 9 with no winner, `gameDraw()` runs.
- `resetGame()` clears the board, re-enables all boxes, and hides the result message.
