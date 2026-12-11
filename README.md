# Connect Four, Harry Potter edition (fork)

**This is a fork.** The project belongs to [AMRYB](https://github.com/AMRYB/An-Intelligent-Connect-Four-Player); every commit in this history is theirs. I forked it while working through Minimax and alpha-beta pruning for an AI course and keep it as a reference implementation. There are no changes of mine in this fork yet.

Read the original repository for the project's own documentation. What is here is a working summary of what the code does and the one bug that stops it running as committed.

## What the code does

- `app.py`: a Flask app serving a landing page, the game page, and a `POST /move` endpoint that the browser calls to get the AI's column.
- `connect4.py`: the board and the search.
  - `minimax` and `minimax_with_alpha_beta`, both with the classic window-based evaluation in `score_position`.
  - `minimax2` and `minimax2_with_alph_beta`, which use `future_chance_score` instead, counting open windows rather than scoring them.
  - `hurestic` and `hurestic2`, greedy one-ply variants (the misspelling is in the original).
  - `winning_move`, `is_terminal_node`, `get_valid_col`, `next_row` for game state.
- Difficulty is search depth: easy 2, medium 4, hard 7.
- The front end (`templates/`, `static/`) is themed with Harry Potter fonts, sounds and video, which come from the original project.

## Known bug as committed

`app.py` imports and calls `render_templates`:

```python
from flask import Flask, render_templates, request, jsonify
...
return render_templates("index.html")
```

Flask has no `render_templates`, so the app fails on the first request with a `NameError`. The fix is to use `render_template` (singular) in the import and in both route bodies.

## Run it after that fix

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install flask numpy
python app.py
```

Then open `http://127.0.0.1:5000/`, choose an algorithm and a difficulty, and play. The `POST /move` endpoint accepts:

```json
{"board": [[0,0,0,0,0,0,0]], "difficulty": "MED", "algorithm": "alpha_beta"}
```

and answers `{"column": 3}`. Algorithm values: `minimax`, `minimax2`, `alpha_beta`, `alpha_beta2`, `hurestic`, `hurestic2`.

## Notes

- Depth 7 without pruning is slow in pure Python; the alpha-beta variants are the ones to use on hard.
- The themed assets and the game design are the original authors' work and keep their terms, not mine.
