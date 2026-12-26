# Personal AI Assistant

A web application built with Python, Flask, and the OpenAI API. It includes two features: an AI Personal Assistant and an Email Summarizer.

## Features

### 1. AI Personal Assistant
- Ask questions in natural language.
- Get AI-generated responses through a web interface.

### 2. Email Summarizer
- Paste the content of a long email.
- Generate a short summary of its key points.

## Tech Stack
- Python
- Flask
- OpenAI API
- HTML and CSS
- python-dotenv

## Project Structure
```text
AIASSISTANT/
├── main.py
├── .env
├── .gitignore
├── README.md
├── static/
│   └── style.css
└── templates/
    └── index.html
```

## Setup and Installation

### 1. Clone the repository
```bash
git clone https://github.com/shivnok/Personal-AI-Assistant.git
cd Personal-AI-Assistant
```

### 2. Install dependencies
```bash
pip install flask openai python-dotenv
```

### 3. Configure the API key
Create a `.env` file in the project root and add your own OpenAI API key:

```env
API_KEY_OPENAI=your_api_key_here
```

Never upload your `.env` file or share your API key.

### 4. Run the application
```bash
python main.py
```

Open the local URL displayed in the terminal in your browser.

## Author
Shivam Kumar