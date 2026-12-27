<p align="right"><a href="README.md"><kbd>&nbsp;🇬🇧&nbsp;English</kbd></a></p>

# ChatGPT Interface

Application de bureau Tkinter pour discuter avec les modèles OpenAI depuis une fenêtre locale. Les messages passent par l'API OpenAI et les réponses s'affichent mot par mot.

## Fonctionnalités

- Chat texte avec choix du modèle (`gpt-3.5-turbo`, `gpt-4`, `gpt-4o-mini`)
- Réponses affichées mot par mot
- Thèmes sombre et clair
- Envoi avec le bouton **Envoyer** ou `Ctrl+Entrée`

## Prérequis

- Python 3 avec Tkinter
- Une clé API OpenAI

## Installation

```bash
pip install openai python-dotenv
```

Crée un fichier `.env` à la racine du projet :

```properties
OPENAI_API_KEY=sk-...
```

## Configuration

| Variable | Rôle |
| --- | --- |
| `OPENAI_API_KEY` | Clé API OpenAI, lue dans `.env` au démarrage |

## Utilisation

```bash
python main.py
```

Choisis un modèle, saisis un message et clique sur **Envoyer** ; **Thème clair/sombre** change de thème.

Le code utilise l'API historique `openai.ChatCompletion` de la bibliothèque Python OpenAI.
