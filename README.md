# Chinese Web App — HSK1 Vocabulary Trainer

A mobile-first web app for learning the 300 words of the new HSK 1 (HSK 3.0): spaced-repetition flashcards, quizzes, a pinyin-matching game and handwriting practice. Private: log in with name + password (no public sign-up).

Live at **https://chinese.shortestpath.nl**.

## Features

- **Study** — SRS flashcards (SM-2): character + pinyin + audio, reveal the meaning, rate yourself (Forgot / Hard / Easy)
- **Quiz** — 4-choice questions in both directions (汉字 → English and English → 汉字)
- **Match** — pair 5 characters with their pinyin (translation shown as a hint); correct match plays the pronunciation
- **Write** — draw the character on a canvas from the English + pinyin prompt, then compare and self-rate
- **Audio** — pronunciation for every word, generated with gTTS on first request and cached
- **Stats** — progress bars, accuracy, daily streak (leaderboard appears when there is more than one user)
- **Login** — password-protected, sessions in an HTTP-only cookie, login attempts throttled

## Tech stack

- **Backend**: Python, FastAPI + uvicorn, SQLite (no ORM)
- **Frontend**: single `index.html`, vanilla JS, no build step
- **Audio**: gTTS (Google Text-to-Speech), cached as MP3
- **Deploy**: Docker Compose

## Quick start

### Docker (production)

```bash
docker compose up -d --build
```

The app listens on `127.0.0.1:8080` (put a reverse proxy with HTTPS in front of it — the session cookie is `Secure`). SQLite data and the audio cache live in `./data/` on the host and survive rebuilds.

Users without a password get the default `admin` on startup and must change it at first login. Forgot the password?

```bash
docker exec chineesebot python web.py reset-password <name>   # back to "admin", logs out all devices
```

### Local development

```bash
pip install -r requirements.txt
python3 web.py            # http://localhost:8080
```

## How the SRS works

Each answer updates the word's SM-2 state per user:

- correct (easy): interval × ease factor, ease nudges up
- correct (hard): interval × 1.3, ease unchanged
- wrong: interval resets to 1 day, ease decreases

The next word to show is picked as: overdue reviews → random unseen word → random fallback.

## Project layout

```
web.py                 # FastAPI app: vocabulary, SQLite, SRS, REST API
static/index.html      # the whole frontend (SPA, vanilla JS)
HSK1_Vocabulary.xlsx   # word list (new HSK 1, 300 words): #, simplified, traditional, pinyin, English
data/                  # SQLite DB + audio cache (created at runtime, not in git)
bot.py                 # legacy Telegram bot (not deployed; needs BOT_TOKEN env)
```

## API

All endpoints except `/api/me`, `/api/login` and `/api/logout` require a logged-in session.

| Method | Path | Purpose |
|---|---|---|
| GET  | `/api/me` | current user `{user_id, name, must_change_password}` |
| POST | `/api/login` | `{name, password}` → sets the `session` cookie |
| POST | `/api/password` | change password `{current, new}` (min 8 chars) |
| POST | `/api/logout` | end the session |
| GET  | `/api/stats` | progress stats |
| GET  | `/api/study/next` | next study card |
| POST | `/api/study/rate` | `{word_id, quality}` — 0 forgot, 1 hard, 2 easy |
| GET  | `/api/quiz/next` | 4-choice question |
| POST | `/api/quiz/answer` | `{word_id, chosen, direction}` (checked server-side) |
| GET  | `/api/match/next` | 5 pairs for the match game |
| POST | `/api/match/attempt` | `{zh_word_id, py_word_id}` |
| GET  | `/api/audio/{word_id}` | pronunciation MP3 |
| GET  | `/api/leaderboard` | users ranked by learned words / accuracy |
| POST | `/api/reset` | wipe your progress |
