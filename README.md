# AI Marketing Review Agent

An AI-powered marketing review workflow built with **n8n** and **Groq**.

## Features

- Receives requests through a Webhook
- Accepts business information
- Uses an AI Agent powered by Groq
- Returns actionable marketing feedback
- Easily extendable with additional AI tools

## Workflow

```
Webhook
    ↓
Business Info
    ↓
AI Agent (Groq)
    ↓
Respond to Webhook
```

## Technologies

- n8n
- Groq API
- AI Agent Node
- Docker

## Project Structure

```
.
├── workflows/
│   └── marketing-review.json
├── screenshots/
│   └── workflow.png
├── docker-compose.yml
├── .env.example
├── README.md
└── .gitignore
```

## Setup

1. Clone the repository.
2. Start n8n with Docker.
3. Import the workflow JSON.
4. Configure your Groq API credentials.
5. Execute the workflow.

## Screenshot

> Add `screenshots/workflow.png` here after uploading it to the repository.

## License

MIT