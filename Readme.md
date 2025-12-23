# Trade Opportunities API

A FastAPI-based service that analyzes Indian market sectors and returns structured
trade opportunity insights using real-time market news.

## Features

- FastAPI backend
- Single analysis endpoint
- Real-time market data using NewsAPI
- Dynamic market analysis
- Structured Markdown reports
- API key authentication
- Rate limiting to prevent abuse
- In-memory storage only

## API Endpoint

GET /analyze/{sector}

### Example

GET /analyze/technology

### Headers

x-api-key: trade-opportunity-key

## Setup Instructions

1. Clone repository
2. Create virtual environment
3. Install dependencies
4. Add `.env` file
5. Run the application

bash
python -m uvicorn main:app --reload
