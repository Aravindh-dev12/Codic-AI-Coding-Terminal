AI Coding Terminal
A custom AI-powered coding shell that builds, edits, and manages projects directly from natural language commands. Designed for developers who want to interact with code through conversational prompts, integrating LLMs, Docker, and advanced terminal features.

Features
Custom Shell & Cursor: Fully interactive terminal with a custom cursor and intelligent command handling.

AI-Powered Code Generation: Integrates Gemini API to interpret natural language and generate or edit Python projects.

Project Management: Build, edit, and organize projects from a single terminal interface.

Docker Integration: Run isolated environments for safe and reproducible code execution.

Extensible & Modular: Easily add new commands, AI models, or workflows.

Cross-Platform: Works in Linux, macOS, and Windows environments supporting Python and Docker.

Tech Stack
Languages: Python

APIs: Gemini LLM API

Containerization: Docker

Terminal Control: Custom shell implementation with advanced cursor management

Other: Optional extensions for code linting, testing, and deployment

Installation
Clone the repository:

git clone https://github.com/Aravindh-dev12/Codic--AI-Coding-Terminal.git
cd ai-coding-terminal
Install dependencies:

pip install -r requirements.txt
Configure Gemini API key:

export GEMINI_API_KEY="your_api_key_here"
Run Docker setup (optional for isolated environments):

docker-compose up
Usage
Start the AI coding terminal:

python main.py
Example commands:

create project my_app → Creates a new Python project

add function for user authentication → Adds Python functions based on natural language

refactor code in utils.py → Refactors existing files with AI assistance

