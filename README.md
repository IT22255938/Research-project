# Voice Learning Module - Complete Project

Full-stack voice-based interactive learning module with gamification for children with special needs.

## Project Structure

\\\
Research-project-complete/
 frontend/          # JavaScript web UI
    src/          # JavaScript modules
    docs/         # Architecture guides
    package.json

 backend/          # Python Flask API
     ml-backend/   # ML services
         src/      # ML modules
         requirements.txt
\\\

## Frontend

Run the web interface:

\\\ash
cd frontend
npm install
npm start
\\\

Open: http://localhost:3000

## Backend

Run the ML API:

\\\ash
cd backend/ml-backend
python -m venv venv
venv\Scripts\activate  # Windows
pip install -r requirements.txt
python app.py
\\\

Open: http://localhost:5000/health

## Full Stack

**Terminal 1 - Frontend:**
\\\ash
cd frontend
npm start
\\\

**Terminal 2 - Backend:**
\\\ash
cd backend/ml-backend
venv\Scripts\activate
python app.py
\\\

Visit: http://localhost:3000

## Features

-  Voice-based learning activities
-  Gamification with badges and leaderboard
-  Adaptive difficulty engine
-  Emotion detection
-  Progress tracking with IRT
-  Text-to-speech feedback
-  Accessibility optimized

## Technology

- **Frontend**: JavaScript (ES6+), HTML5, CSS3
- **Backend**: Python 3.14, Flask, scikit-learn, librosa
- **ML**: Intent recognition, emotion detection, IRT modeling

## Author

IT22255938 (SLIIT)
