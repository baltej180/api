# BFHL REST API

A production-ready REST API with multiple mathematical operations and AI integration.

## Features

- **GET /health** - Health check endpoint
- **POST /bfhl** - Multi-operation API supporting:
  - `fibonacci` - Generate Fibonacci series
  - `prime` - Filter prime numbers from array
  - `lcm` - Calculate Least Common Multiple
  - `hcf` - Calculate Highest Common Factor
  - `AI` - AI-powered responses using Google Gemini

## Tech Stack

- Node.js
- Express.js
- Google Generative AI (Gemini)

## Installation

```bash
npm install
```

## Configuration

Create a `.env` file with:

```env
PORT=8000
OFFICIAL_EMAIL=your_email@chitkara.edu.in
GEMINI_API_KEY=your_google_gemini_api_key
```

Get your free Gemini API key from: https://aistudio.google.com

## Running Locally

```bash
npm start
```

Server runs on `http://localhost:8000`

## API Endpoints

### GET /health

Returns server health status.

**Response:**
```json
{
  "is_success": true,
  "official_email": "your_email@chitkara.edu.in"
}
```

### POST /bfhl

Processes mathematical operations.

**Request Examples:**

Fibonacci:
```json
{
  "fibonacci": 7
}
```

Prime filtering:
```json
{
  "prime": [2, 4, 7, 9, 11]
}
```

LCM:
```json
{
  "lcm": [12, 18, 24]
}
```

HCF:
```json
{
  "hcf": [24, 36, 60]
}
```

AI:
```json
{
  "AI": "What is the capital city of Maharashtra?"
}
```

**Response Format:**
```json
{
  "is_success": true,
  "official_email": "your_email@chitkara.edu.in",
  "data": "result_here"
}
```

## Error Handling

Invalid requests return 400 status code:
```json
{
  "is_success": false,
  "official_email": "your_email@chitkara.edu.in"
}
```

## Deployment

### Vercel

1. Push to GitHub
2. Go to https://vercel.com
3. Import repository
4. Add environment variables
5. Deploy

### Railway

1. Go to https://railway.app
2. New Project → Deploy from GitHub
3. Select repository
4. Add environment variables
5. Deploy

### Render

1. Go to https://render.com
2. New Web Service
3. Connect GitHub repository
4. Set build command: `npm install`
5. Set start command: `npm start`
6. Add environment variables
7. Deploy

## Testing

Use curl or Postman to test endpoints:

```bash
# Health check
curl http://localhost:8000/health

# Fibonacci
curl -X POST http://localhost:8000/bfhl \
  -H "Content-Type: application/json" \
  -d '{"fibonacci": 7}'
```

## License

MIT
