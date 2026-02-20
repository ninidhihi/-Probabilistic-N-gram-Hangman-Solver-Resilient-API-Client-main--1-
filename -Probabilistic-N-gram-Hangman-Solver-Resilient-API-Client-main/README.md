# Probabilistic N-gram Hangman Solver — Resilient API Client

A Hangman solver that builds character n-gram frequency tables (1–5 grams) from a training dictionary and uses a blended n-gram strategy to pick the best next letter. Includes an HTTP client with latency probing, retries, and exponential backoff for interacting with a Hangman game server.

---

## 🚀 Features

- Builds 1–5 character n-gram tables from a dictionary
- Sliding-window scoring that uses windows with exactly one blank
- Blended probability model:
  - P = 0.40·P5 + 0.25·P4 + 0.20·P3 + 0.10·P2 + 0.05·P1
- Automatically excludes guessed letters
- Adaptive recalibration of dictionary when remaining tries ≤ 5
- Robust HTTP client with:
  - latency probing
  - automatic retries
  - exponential backoff
- Fallback heuristics (vowel bias)
- Clean modular design for testing & debugging

---

## 📁 Project Structure
project/
│── solver/
│ ├── build_ngrams.py
│ ├── play.py
│ ├── solver.py
│ └── utils.py
│── data/
│ └── words_250000_train.txt
│── hangman_api.py
│── config.json
│── README.md

---

## 🔧 Requirements

- Python 3.8+
- Install dependencies:
  bash
--pip install requests

## 🧠 How the Solver Works
1️⃣ Build N-grams (1 to 5 characters)

Use a wordlist (one lowercase word per line)

For each word, slide windows of length 1–5 and count patterns

2️⃣ Per-turn Scoring

Given a mask like:
_ p p _ e
Remove spaces → _pp_e

For k = 5 → 1:

Extract windows of size k

Only use windows with exactly one _

Count possible letters using k-gram tables

Normalize each Pk

Blend them using configured weights

Choose the letter with the highest probability

3️⃣ Adaptive Mode

If tries_remaining ≤ 5:

Remove dictionary words containing known wrong letters

Rebuild n-grams for sharper prediction

🌐 API Client (Game Interaction)
Endpoints used:

GET /new_game?practice=true

POST /guess_letter

GET /my_status

Features:

Select fastest base URL

Retry on network errors

Exponential backoff

TLS verification (configurable)

Example:
from hangman_api import HangmanAPI
from solver import HangmanSolver

api = HangmanAPI()
solver = HangmanSolver()

game = api.start_game(practice=True)
mask = game["word"]
tries = game["tries_remains"]
guessed = set()

while tries > 0:
    letter = solver.guess(mask, guessed, tries)
    guessed.add(letter)

    resp = api.guess_letter(game["game_id"], letter)
    mask = resp["word"]
    tries = resp["tries_remains"]

    if resp["status"] in ("failed", "success"):
        break

▶️ Run Commands
Build N-grams
python -m solver.build_ngrams --dict ./data/words_250000_train.txt --out ngrams.pkl

Play a game
python -m solver.play --practice True --ngrams ngrams.pkl

🧪 Testing Tips

Log probability distributions at each n-gram level

Verify:

windows have exactly one _

guessed letters are omitted

Seed randomness during vowel fallback for reproducible results

⚠️ Limitations

Words not in training dictionary may reduce accuracy

Unigrams downweight repeated letters intentionally

Rebuilding n-grams is expensive; use selectively

📈 Future Improvements

Regex pre-filtering dictionary based on mask

Add-k smoothing / backoff models

Word-length specific priors

Learnable n-gram weights

Cache probabilities for repeated masks

Entropy-based query strategy

🤝 Contributing

Pull requests are welcome!
Please include tests for:

n-gram window extraction

probability blending

dictionary filtering
