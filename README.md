# Git2Prompt

Convert any public GitHub repository into an AI-ready prompt with a single API request.

Git2Prompt extracts the contents of a GitHub repository and returns a clean, structured prompt optimized for use with large language models such as ChatGPT, Claude, Gemini, DeepSeek, and other AI assistants. Similar tools typically package repositories into LLM-friendly text for analysis and prompting.

## Features

* 🚀 Convert any public GitHub repository into an AI-ready prompt
* 🔗 Accepts both GitHub URLs and `owner/repository`
* ⚡ Fast Express-based REST API
* 📄 Returns plain text ready to paste into any LLM
* 🪶 Lightweight and easy to deploy

## Installation

```bash
git clone https://github.com/iamglitch404/git2prompt.git
cd git2prompt
npm install
```

## Run

```bash
npm start
```

or

```bash
node index.js
```

The server starts on:

```text
http://localhost:3000
```

## API

### Endpoint

```http
GET /githubprompt
```

### Parameters

| Name  | Required | Description                                 |
| ----- | -------- | ------------------------------------------- |
| `url` | ✅        | GitHub repository URL or `owner/repository` |

### Examples

Repository name:

```text
GET /githubprompt?url=vercel/next.js
```

GitHub URL:

```text
GET /githubprompt?url=https://github.com/vercel/next.js
```

Example request:

```bash
curl "http://localhost:3000/githubprompt?url=vercel/next.js"
```

## Response

Returns a plain-text prompt generated from the repository, ready to be used with your preferred AI model.

## Requirements

* Node.js 18+
* Internet connection

