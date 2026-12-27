<p align="right"><a href="README.fr.md"><kbd>&nbsp;🇫🇷&nbsp;Français</kbd></a></p>

# ChatGPT Interface

Tkinter desktop app to chat with OpenAI models from a local window. Messages are sent through the OpenAI API and answers appear word by word.

## Features

- Text chat with model selector (`gpt-3.5-turbo`, `gpt-4`, `gpt-4o-mini`)
- Answers displayed word by word
- Dark and light themes
- Send with the **Envoyer** button or `Ctrl+Enter`

## Requirements

- Python 3 with Tkinter
- An OpenAI API key

## Installation

```bash
pip install openai python-dotenv
```

Create a `.env` file at the project root:

```properties
OPENAI_API_KEY=sk-...
```

## Configuration

| Variable | Role |
| --- | --- |
| `OPENAI_API_KEY` | OpenAI API key, read from `.env` at startup |

## Usage

```bash
python main.py
```

Pick a model, type a message and click **Envoyer**; **Thème clair/sombre** switches the theme.

The code uses the legacy `openai.ChatCompletion` API of the OpenAI Python library.
