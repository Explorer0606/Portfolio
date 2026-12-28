# KI-Anfragen-Assistent

Lernprojekt: Eine Kundenanfrage kommt rein, eine lokale KI schreibt einen Antwortentwurf und schickt ihn per Telegram zur Freigabe.

## Technik
- n8n (in Docker)
- Ollama mit gemma3:12b
- Telegram-Bot

## Ablauf
Anfrage → n8n → Ollama → Telegram

## Screenshot
![Telegram](screenshot.png)
