# Four in a Row

A human-versus-computer strategy game written in **32-bit x86 assembly** using MASM and Irvine32. Built for the **CEL324 Computer Organization and Assembly Language Lab** at Bahria University, Islamabad.

Play in the console or open the native Win32 demo. Both interfaces use the same assembly game engine.

## Build and run

**Requirements:** Windows, Visual Studio with the C++ desktop development tools and Windows SDK, and Irvine32. The build script expects `Irvine32.inc` and `Irvine32.lib` in `C:\Irvine` by default.

1. Open the **x86 Native Tools Command Prompt for Visual Studio**.
2. Navigate to the folder containing `build.cmd`.
3. Run:

```bat
build.cmd
build\FourInARow.exe
```

If Irvine32 is in a different folder, set its location before building:

```bat
set "IRVINE_DIR=C:\Your\Irvine"
```

## How to play

| Menu choice | Action |
| --- | --- |
| `1` | Play in the console. Type a column number from **1–7**, then press Enter. Type `0` during a match to return to the menu. |
| `2` | Open the GUI demo. Click a numbered column to place your piece or click **Restart** to clear the board. |
| `3` | Read the instructions. |
| `0` | Exit from the main menu. |

You play as **X** and the computer plays as **O**. A piece falls into the lowest empty cell in its column. Connect four pieces horizontally, vertically, or diagonally to win. A full board without a winner is a draw.

## How it works

- **Board storage.** The 6 × 7 board is a 42-byte row-major array. Each byte stores an empty cell, a human piece, or a computer piece.
- **Turn handling.** The engine rejects invalid or full columns, places the piece, and checks for a win or draw after each valid move.
- **Computer opponent.** Two-ply minimax tries a computer move and looks at the possible human replies. It scores the worst reply for each candidate, undoes the simulated moves, and chooses the column with the highest score. A simple center-column heuristic scores positions at the search limit.

## Source files

| File | Purpose |
| --- | --- |
| `main.asm` | Console menu, input validation, and board display |
| `board.asm` | Board storage, piece placement, and win and draw checks |
| `computer.asm` | Turn handling, minimax search, and position scoring |
| `gui.asm` | Win32 dialog, button handling, and board updates |
| `game.inc` | Shared constants and procedure declarations |
| `game.rc` | Win32 dialog layout |
| `build.cmd` | Assembles, compiles the resource, and links the executable |

## Demo video

Open ## Demo video

https://github.com/user-attachments/assets/13baa4ed-f694-4a0d-b050-86146281c171 to download the narrated project demo.

## Project team

- Seenan Bin Wahid
- Abdullah Mehmood

