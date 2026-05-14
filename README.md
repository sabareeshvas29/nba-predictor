# NBA Player Performance Predictor

A machine learning application that predicts NBA player performance and identifies breakout candidates using real NBA data.

Built as a portfolio project to develop skills in data engineering, machine learning, and MLOps.

## Features

- Automated data pipeline pulling real NBA stats from the official NBA Stats API
- ML models predicting next-season Player Efficiency Rating (PER)
- Breakout candidate detector identifying undervalued players
- REST API serving predictions via FastAPI
- Natural language Q&A interface using RAG (LangChain + Hugging Face)
- Deployed on AWS with Docker

## Tech Stack

| Layer | Tools |
|---|---|
| Data | Python, Pandas, NumPy, NBA API |
| Storage | PostgreSQL, SQLAlchemy |
| ML | scikit-learn, Matplotlib, Seaborn |
| Backend | FastAPI, Pydantic |
| AI/RAG | LangChain, Hugging Face |
| Deployment | Docker, AWS |

## Project Structure

\```
nba-predictor/
├── data/
│   ├── raw/          # Data as pulled from API, never modified
│   └── processed/    # Cleaned and feature-engineered data
├── notebooks/        # Exploratory analysis and experiments
├── src/
│   ├── ingestion/    # API calls and database writes
│   ├── features/     # Feature engineering
│   ├── models/       # Training, evaluation, serialization
│   └── api/          # FastAPI app and route handlers
├── tests/            # Unit tests
├── .env.example      # Template for environment variables
├── requirements.txt
└── README.md
\```

## Setup

_Instructions will be added as the project develops._

## Status

Phase 1 in progress: Data pipeline and storage.