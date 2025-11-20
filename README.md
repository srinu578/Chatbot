📌 AI Chatbot with Function Calling (FastAPI + OpenAI + Real Integrations)

This project is an AI-powered function-calling chatbot built using FastAPI and OpenAI GPT models.
The chatbot intelligently decides when to call backend functions such as:

📧 Send Email

🌦️ Get Live Weather

📝 Create Tasks

💾 Log all interactions in SQLite database

A simple frontend is included for user interaction.

🚀 Features
🔹 1. Function Calling with OpenAI

The chatbot uses OpenAI models to generate responses and automatically trigger backend functions using structured arguments.

🔹 2. Real Integrations

This project includes real-world functionality:

Send emails using SMTP (Gmail)

Fetch live weather data using OpenWeatherMap API

Create tasks & store them in logs (SQLite)

🔹 3. FastAPI Backend

Clean API endpoints

Static file hosting

CORS enabled

Robust logging

🔹 4. Frontend UI

A small HTML + JavaScript chat interface for easy testing.

🔹 5. SQLite Database Logging

Stores:

User messages

Function calls

Final responses

Timestamps
📚 Technologies Used

FastAPI

OpenAI GPT Models

SMTP (Gmail Email API)

OpenWeatherMap API

SQLite + SQLAlchemy

HTML / JavaScript

Docker

🎥 What to Show in Assignment Demo

When recording your demo:

Show the frontend UI

Ask chatbot to:

Send an email

Get weather

Create a task

Show SQLite DB file

Show terminal logs

Explain the workflow (API → Model → Function → Response)

🧠 Architecture Overview
User → Frontend → FastAPI → OpenAI Model → Function Call
                                ↓
                              functions.py
                                ↓
                       SMTP / Weather API / Database
