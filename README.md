<p align="center"><a href="https://dhruvj2k4.github.io/#print-happy"><img width="147" src=".github/readme/happy.png" alt="A smiling flower for the ten-frame example"></a></p>

# Happy.me

*A student project with Varun Selvakumar.*

What would change if a chat interface used a short sequence of facial expressions as another input? This experiment aggregates seven possible expression labels across ten photos and passes the most frequent label to Gemini alongside the conversation.

[Advance ten illustrated frames](https://dhruvj2k4.github.io/#print-happy) and see which category wins the vote. This example runs locally with synthetic labels and uses no camera.

> **Privacy and scope** · Use only with consent, in a private, single-user environment. Frames go to the server you run. Chat text and the selected label go to Google. The server shares one expression state across sessions. A facial expression cannot establish how someone feels. This project provides no medical advice or therapy.

## A ten-frame interaction

![Ten frames, face detection, expression classification, aggregation and language model response](.github/readme/how.svg)

The classifier uses the FER2013 categories. Aggregating across frames reduces the influence of a single blink. The chat service also stores a short conversation summary for later use.

| Read first | What's in it |
|---|---|
| [`routers/emotion.py`](backend/app/routers/emotion.py) | Aggregate ten predictions |
| [`utils/gemini.py`](backend/app/utils/gemini.py) | What Gemini is told, and how chats are remembered |
| [emotion_model](https://github.com/DhruvJ2k4/emotion_model) | Expression classifier, in its own repo |

## Run it

> **Required model artifact** · Supply trained `cnn_full_model.pth` weights before starting the backend. Neither repository includes these weights.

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

MIT licence, see [LICENSE](LICENSE).
