# Voice Learning Module - Backend

Python Flask API providing ML services for the Voice Learning Module.

## Features
- Emotion detection from audio/text
- Natural language understanding (NLU)
- Audio feature extraction
- Item Response Theory (IRT) student modeling
- REST API for frontend integration

## Quick Start

\\\ash
cd ml-backend
python -m venv venv
venv\Scripts\activate  # Windows
source venv/bin/activate  # macOS/Linux
pip install -r requirements.txt
python app.py
\\\

API runs on http://localhost:5000

## Folder Structure

- \ml-backend/\
  - \src/audio/\ - Audio processing
  - \src/emotion/\ - Emotion classification
  - \src/nlu/\ - Intent recognition
  - \src/models/\ - IRT model
  - \src/api/\ - API routes

## Health Check

\\\ash
curl http://localhost:5000/health
\\\

## Connect to Frontend

Ensure frontend is configured to call http://localhost:5000

See frontend repo for setup: [Research-project-frontend](https://github.com/IT22255938/Research-project-frontend)
