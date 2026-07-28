# Day 1 - First LLM Application using Groq API

This project demonstrates how to interact with a Large Language Model (LLM) using the Groq Python SDK.

## Features

- Load API key securely using `.env`
- Connect to the Groq API
- Send prompts to the Llama 3.3 70B Versatile model
- Display the AI-generated response

## Technologies Used

- Python
- Groq SDK
- python-dotenv

## Project Structure

```
day1/
├── hello_llm.py
├── .env.example
├── .gitignore
├── README.md
├── pyproject.toml
└── uv.lock
```

## Installation

Clone the repository:

```bash
git clone https://github.com/Pluto200508/padho-ai-engineer.git
```

Move into the project:

```bash
cd padho-ai-engineer/Week1/day1
```

Install dependencies:

```bash
uv sync
```

Create a `.env` file:

```env
GROQ_API_KEY=your_api_key_here
```

Run the project:

```bash
python hello_llm.py
```

## Example Prompt

```
Do you know Padho with Pratyush?
```

## Author

Tathagata Debnath