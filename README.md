<p><img src=".github/readme/banner.svg" width="100%" alt="Happy.me, with a moving face drawn out of the project's own code"></p>

A chat companion that looks at your face before it answers. It takes ten quick photos, works out your mood, and writes back with that in mind.

[How it works](#how-it-works) &nbsp; [Run it](#run-it) &nbsp; [What it gets wrong](#what-it-cant-do-yet)

**July 2025: student project.** In December 2026 I repaired the install and the chat memory, which had only been keeping your first message. One file is still missing, see below.

> Happy.me is a student experiment. It isn't medical advice or therapy. If you're struggling, please talk to someone you trust or a local helpline.

## How it works

One photo catches you mid-blink. So it takes ten, reads each one, and goes with the mood it saw most often.

<p><img src=".github/readme/how.svg" width="100%" alt="Ten photos, then MediaPipe finds the face, an Xception model reads one of seven moods, the most common wins, and Gemini writes the reply"></p>

The seven moods are angry, disgust, fear, happy, neutral, sad and surprise. The reply comes from Google's Gemini, which gets your message, the mood, and the chat so far. Say "bye" and it writes itself a short summary, so next time it remembers what you talked about.

| Read first | What's in it |
|---|---|
| [`routers/emotion.py`](backend/app/routers/emotion.py) | Ten photos in, one mood out |
| [`utils/gemini.py`](backend/app/utils/gemini.py) | What Gemini is told, and how chats are remembered |
| [emotion_model](https://github.com/DhruvJ2k4/emotion_model) | The model that reads faces, in its own repo |

## Run it

> **You can't run the whole thing yet.** The trained file, `cnn_full_model.pth`, isn't in either repo. The web app and the server's code both work, but without that file the server won't start.

If you have the file, or train your own, you need Python 3.10, Node, a Postgres database and a Gemini key.

```bash
git clone --recurse-submodules https://github.com/DhruvJ2k4/Happy.me-Chatbot.git
cd Happy.me-Chatbot
python3.10 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cd backend
```

Put `cnn_full_model.pth` in `backend/app/emotion_model/emotion_model/`, then make `backend/.env`:

```bash
DATABASE_HOSTNAME=localhost
DATABASE_PORT=5432
DATABASE_NAME=happyme
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=
SECRET_KEY=any-long-random-text
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
GEMINI_API_KEY=
GEMINI_MODEL=gemini-1.5-flash
```

```bash
PYTHONPATH=app/emotion_model/emotion_model uvicorn app.main:app --port 8000
```

The web app, in a second terminal:

```bash
cd frontend
npm ci --legacy-peer-deps
npm run dev
```

Then open `localhost:3000`.

## What it can't do yet

- **It keeps one mood for everybody.** If two people use the same server, the second person's face changes the first person's replies.
- A face isn't a feeling. The model learned from FER2013, a set of small grey face photos, and I have no accuracy figure for it.
- Your photos go to the server you run. Your messages and mood go to Google.

Varun Selvakumar worked on it too. MIT licence, see [`LICENSE`](LICENSE).

---

More by dhruv: [ASL live words](https://github.com/DhruvJ2k4/ASL_liveWordsRecognition_webSockets) reads signs from a webcam, and [ElectricGuitar101](https://github.com/DhruvJ2k4/electricguitar101) listens to a guitar.
