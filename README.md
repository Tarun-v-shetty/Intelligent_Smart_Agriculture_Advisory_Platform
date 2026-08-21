Smart Agriculture Advisory Platform

An AI-powered agriculture advisory platform delivering crop recommendations, disease diagnosis, fertilizer guidance, and weather-aware insights for farmers — built with FastAPI, React, and Google Gemini AI.

Stack: FastAPI · React · PostgreSQL · SQLAlchemy · JWT · Google Gemini AI

Features
Crop recommendations based on farmer and field data
Disease diagnosis guidance
Fertilizer recommendations
Weather-aware insights
Multilingual chatbot assistance
JWT-authenticated REST APIs for managing farmer, crop, and agricultural data
Running it locally
Prerequisites
Python 3.11+, Node 18+, PostgreSQL 15
A Gemini API key (see setup below)
Setup
cp backend/.env.example backend/.env
# edit backend/.env and set GEMINI_API_KEY, DATABASE_URL, JWT_SECRET_KEY
Backend
cd backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
Frontend
cd frontend
npm install
npm run dev
Frontend: http://localhost:5173 (or as configured)
Backend docs: http://localhost:8000/docs
Notes

See FUNCTIONS_EXPLANATION.md for details on individual feature logic, and README-API-KEY.md for Gemini API key setup instructions.

Author

Built by Tarun Vinay Shetty — team project, full-stack contributor (backend, database design & frontend).
