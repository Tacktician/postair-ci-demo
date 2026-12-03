# PostAir CI demo

Demo repo for the "Automated API testing in Postman" video series.
The OpenAPI spec lives in `api/`. The Postman workspace, collection and CI workflows are built up over the series.

## Setup

1. Install dependencies:

   ```bash
   npm install
   ```
2. Copy the environment template and set your API key (the server validates `x-api-key` against this value):

   ```bash
   cp env.example .env
   ```
   Edit the `.env` and set `WEATHER_API_KEY` to a non-empty secret. Optionally set `PORT` (default is `3000`).
   > For `localhost` testing you can use `1234` as a test key.
4. Start the server:
   ```bash
   npm start
   ```
   The app listens on `http://localhost:${PORT:-3000}` (see `PORT` in `.env`)