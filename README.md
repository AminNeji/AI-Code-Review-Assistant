Multi-Agent Python Code Reviewer

A Python code reviewer powered by OpenRouter free models (e.g., meta-llama/llama-3.2-3b-instruct:free) that uses three agents to review beginner-level Python code:

Code Reader Agent – Explains code clearly for beginners.

Bug Finder Agent – Detects syntax, indentation, logical, and variable mistakes.

Suggestion Agent – Recommends improvements such as better formatting, variable names, and Python best practices.

It can review either a Python file by path or pasted code.

Features

✅ Multi-agent system (Code Reader, Bug Finder, Suggestion)

✅ Supports Python file path input

✅ Handles empty files and invalid paths

✅ Secure API key usage via OpenRouter

✅ Uses a fast free LLaMA model for reduced latency

Requirements

Python 3.10+

openai Python library (pip install openai)

OpenRouter API key with access to free LLaMA or DeepSeek models

Optional GPU for faster performance (8B+ models are large)

Setup

Clone the repository or copy the script.

Install dependencies:

pip install openai


Set your OpenRouter API key as an environment variable:

Windows (PowerShell):

setx OPENROUTER_API_KEY "your_openrouter_api_key"


Mac/Linux:

export OPENROUTER_API_KEY="your_openrouter_api_key"


Make sure you have Python files you want to test.

Usage

Run the reviewer script:

python reviewer.py

File Review

When prompted:

Enter the path to your Python file:


Type the path to your .py file, e.g.:

C:\Users\YourName\Desktop\example.py


or

/home/user/example.py

Output

The script prints a final report:

📘 CODE EXPLANATION – Explains the code for beginners

🐞 BUG REPORT – Detects common beginner mistakes

✨ IMPROVEMENT SUGGESTIONS – Proposes better practices and improvements

Configuration

Model Used:

MODEL_NAME = "meta-llama/llama-3.2-3b-instruct:free"
