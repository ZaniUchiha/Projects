<!-- ...existing code... -->
# Tic Tac Toe (Console)

A simple console Tic-Tac-Toe game in Python with a basic minimax AI.

## What this does
- Implements a 3x3 Tic-Tac-Toe board and allows a human player ("X") to play against an AI ("O").
- AI uses a minimax algorithm with a depth limit (`MAX_DEPTH`) to choose moves.
- Displays the board in the console and prints simple AI "thinking" text.

## Files
- `Tic_Tac_toe.py` — main game implementation (console). See functions like `printBoard`, `PlayerInput`, `minimax`, and `findBestMove`.

## How to run
1. Ensure you have Python 3 installed.
2. From the project folder run:
```sh
python Tic_Tac_toe.py
```
3. Follow prompts in the console. When prompted, enter a number 1–9 to place an "X" on the board.

## Gameplay notes
- Board positions are numbered 1–9 (left-to-right, top-to-bottom).
- The human always plays "X". The AI plays "O".
- The game detects wins and ties and will print the result.

## Key functions (implemented in `Tic_Tac_toe.py`)
- `printBoard` — prints the board to console.  
- `read_int` — safe integer input with bounds checking.  
- `PlayerInput` — handles player move input and validation.  
- `checkwin` / `checktie` — game end checks.  
- `switchPlayer` — toggles the current player.  
- `checkGameOver` — prints winner/tie and stops the loop.  
- `evaluateBoard` — evaluates terminal board states for minimax.  
- `minimax` — recursive minimax implementation with depth limit.  
- `findBestMove` — iterates possible moves and selects the best for AI.  
- `ai_text` — prints AI "thinking" text with delay.

## Notes / Improvements
- The minimax implementation relies on global `Winner` set by `checkwin`. Consider refactoring `checkwin` to return the winner without relying on globals for clarity and correctness.
- Add input validation to avoid recursion in `PlayerInput` when the user repeatedly selects occupied spots.
- Optionally remove or increase `MAX_DEPTH` for stronger play (or use alpha-beta pruning for efficiency).

## License
This is a small personal project; modify as needed.

```<!-- filepath: c:\Users\Hassan Computer\Documents\Tic_Tac_Toe\readme.md -->
<!-- ...existing code... -->
# Tic Tac Toe (Console)

A simple console Tic-Tac-Toe game in Python with a basic minimax AI.

## What this does
- Implements a 3x3 Tic-Tac-Toe board and allows a human player ("X") to play against an AI ("O").
- AI uses a minimax algorithm with a depth limit (`MAX_DEPTH`) to choose moves.
- Displays the board in the console and prints simple AI "thinking" text.

## Files
- `Tic_Tac_toe.py` — main game implementation (console). See functions like `printBoard`, `PlayerInput`, `minimax`, and `findBestMove`.

## How to run
1. Ensure you have Python 3 installed.
2. From the project folder run:
```sh
python Tic_Tac_toe.py
```
3. Follow prompts in the console. When prompted, enter a number 1–9 to place an "X" on the board.

## Gameplay notes
- Board positions are numbered 1–9 (left-to-right, top-to-bottom).
- The human always plays "X". The AI plays "O".
- The game detects wins and ties and will print the result.

## Key functions (implemented in `Tic_Tac_toe.py`)
- `printBoard` — prints the board to console.  
- `read_int` — safe integer input with bounds checking.  
- `PlayerInput` — handles player move input and validation.  
- `checkwin` / `checktie` — game end checks.  
- `switchPlayer` — toggles the current player.  
- `checkGameOver` — prints winner/tie and stops the loop.  
- `evaluateBoard` — evaluates terminal board states for minimax.  
- `minimax` — recursive minimax implementation with depth limit.  
- `findBestMove` — iterates possible moves and selects the best for AI.  
- `ai_text` — prints AI "thinking" text with delay.

## Notes / Improvements
- The minimax implementation relies on global `Winner` set by `checkwin`. Consider refactoring `checkwin` to return the winner without relying on globals for clarity and correctness.
- Add input validation to avoid recursion in `PlayerInput` when the user repeatedly selects occupied spots.
- Optionally remove or increase `MAX_DEPTH` for stronger play (or use alpha-beta pruning for efficiency).

## License
This is a small personal project; modify as needed.
