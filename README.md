# Multi-LLM AI Chatbot using LangChain

This project is a beginner-friendly Multi-LLM chatbot built with Python and LangChain.  
It uses Google Gemini as the primary model and OpenRouter as a backup model.

## Features

- Takes real user input from terminal
- Uses Gemini as the main LLM
- Uses OpenRouter as backup if Gemini fails
- Secure API key handling using `.env`
- Built with LangChain message format
- Simple fallback logic using Python `try/except`

## Tech Stack

- Python
- LangChain
- Google Gemini API
- OpenRouter API
- python-dotenv

## How It Works

1. User enters a question
2. The app sends the question to Gemini
3. If Gemini works, answer is shown
4. If Gemini fails, OpenRouter is used as backup
5. The app shows which model answered

## Project Flow

User Question → Gemini → If Failed → OpenRouter → Final Answer

## Setup

Install dependencies:

```bash
pip install -r requirements.txt
