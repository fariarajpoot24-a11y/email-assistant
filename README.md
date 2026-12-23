# AI Email Assistant (Python)

Windows (VS Code terminal):

    python -m venv venv
    venv\Scripts\python -m pip install -r requirements.txt
    copy .env.example .env
    venv\Scripts\python app.py

macOS / Linux:

    python3 -m venv venv
    venv/bin/python -m pip install -r requirements.txt
    cp .env.example .env
    venv/bin/python app.py

Put your key (openrouter.ai/keys) in `.env` before running, then open http://localhost:5000
Never share `.env`. Pasted text is sent to OpenRouter, so avoid confidential emails.
