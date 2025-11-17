**Slot Machine — README**

- **Description:** Simple Python slot machine program with a small set of features (interactive play, non-interactive auto-run, session persistence).
- **Main file:** `main.py` — full-featured program (interactive prompts, deposit/withdraw, `--auto-spins` mode, session persistence to `session_history.json`).
- **Session file:** `session_history.json` — stores a list of session summaries (start, end, net, timestamp).

**Quick Start**
- **Interactive run:**
```powershell
python main.py
```
- **Non-interactive auto-run example:**
```powershell
python main.py --auto-spins 100 --bet 1 --lines 1 --deposit 50 --seed 42
```

**How To Play (short)**
- 1) Run `python main.py` to start the game.
- 2) When prompted, deposit an amount to begin your session.
- 3) Press Enter to spin or type `d` to deposit more, `w` to withdraw, or `q` to quit.
- 4) Choose how many lines to play (1 to 3) and a bet per line.
- 5) The slot will spin and show results; wins (if any) are added to your balance.
- 6) When finished, type `q` to quit — your session summary is appended to `session_history.json`.