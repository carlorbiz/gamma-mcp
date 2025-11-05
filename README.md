# Gamma MCP Server

Model Context Protocol (MCP) server for Gamma AI presentation generation API.

## Features

- Generate AI-powered presentations, documents, and social posts
- Poll for generation status
- Export to PDF/PPTX
- Support for 60+ languages

## Endpoints

### POST /generate
Create a new presentation, document, or social post.

**Request Body:**
```json
{
  "inputText": "Create a pitch deck about sustainable energy solutions",
  "format": "presentation",
  "numCards": 12,
  "additionalInstructions": "Make the titles catchy",
  "exportAs": "pdf"
}
```

**Response:**
```json
{
  "generationId": "abc123xyz"
}
```

### GET /generations/{generation_id}
Get the status and URLs of a generation request.

**Response:**
```json
{
  "generationId": "abc123xyz",
  "status": "completed",
  "gammaUrl": "https://gamma.app/docs/...",
  "pdfUrl": "https://...",
  "credits": {
    "deducted": 150,
    "remaining": 3000
  }
}
```

## Environment Variables

- `GAMMA_API_KEY`: Your Gamma API key

## Rate Limits

- Pro/Ultra users: 50 generations per hour
- Polling recommendation: ~5 second intervals

## Deployment

### Railway
1. Push this repo to GitHub
2. Create new Railway project from GitHub repo
3. Add environment variable `GAMMA_API_KEY`
4. Railway will auto-detect and deploy

### Local Development
```bash
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8001
```

## API Documentation

Once deployed, visit `/docs` for interactive API documentation.

## Author

Created for Manus AI integration with Gamma.
