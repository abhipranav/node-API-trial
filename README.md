# Wild Horizons API

A simple Node.js API server that provides data about the planet's most interesting and unique destinations. This project serves a dataset of natural wonders, historical sites, and off-limits locations, allowing users to query destinations by continent, country, and other filters.

## Features

- RESTful API endpoints for retrieving destination data.
- Filtering by query parameters (continent, country, public access status).
- Path-based filtering for continents and countries.
- CORS-enabled for cross-origin requests.

## Installation

1. Clone the repository:
   ```sh
   git clone <repository-url>
   cd wild-horizons
   ```

2. Install dependencies (if any):
   ```sh
   npm install
   ```

## Usage

Start the server:
```sh
npm start
```

The server will run on `http://localhost:8000`.

## API Endpoints

### GET /api
Retrieve all destinations or filter by query parameters.

- Query parameters:
  - `continent`: Filter by continent (e.g., `?continent=Asia`).
  - `country`: Filter by country (e.g., `?country=USA`).
  - `is_open_to_public`: Filter by public access (true/false, e.g., `?is_open_to_public=true`).

Example: `GET /api?continent=Europe&is_open_to_public=true`

### GET /api/continent/{continent}
Retrieve destinations by continent.

Example: `GET /api/continent/Asia`

### GET /api/country/{country}
Retrieve destinations by country.

Example: `GET /api/country/New Zealand`

### Error Handling
- Returns 404 for invalid routes with a JSON error message.

## Project Structure

- [`server.js`](server.js): Main server file handling HTTP requests.
- [`data/data.js`](data/data.js): Dataset of destinations.
- [`database/db.js`](database/db.js): Database abstraction layer.
- [`utils/`](utils/): Utility functions for data filtering and JSON responses.
  - [`getDataByPathParams.js`](utils/getDataByPathParams.js): Filters data by path parameters.
  - [`getDataByQueryParams.js`](utils/getDataByQueryParams.js): Filters data by query parameters.
  - [`sendJSONResponse.js`](utils/sendJSONResponse.js): Sends JSON responses with headers.

## Technologies

- Node.js
- ES Modules

## License

ISC