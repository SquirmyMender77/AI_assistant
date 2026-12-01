# AI_assistant

A command-line chat assistant in Python, built on the Gemini API. It keeps the conversation in a message-history list, resends it each turn so the model recalls the conversation, and saves the history to a JSON file after every reply. It uses the `gemini-3.5-flash-lite` model.

## Setup

Install the dependency:

```
pip install -r requirements.txt
```

Set your Gemini API key as an environment variable (get a key from Google AI Studio):

```
export GEMINI_API_KEY=your-key-here
```

## Run

```
python AI.py
```

Type `quit` to exit. Conversation history is saved to `AI_history.json` in the same folder. That file is gitignored: it is your chat history, not part of the project.
