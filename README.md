# URL Shortener

A simple URL shortener service built with Go, created during the Rocketseat Go course.

## Features

- Shorten long URLs into unique 8-character codes
- Redirect short URLs to their original destinations
- RESTful API endpoints
- Secure random code generation
- Input validation

## Prerequisites

- Go 1.21 or higher

## Getting Started

1. Clone the repository
```bash
git clone https://github.com/gabrielbarretoo/go-short-url.git
cd short-url
```

2. Run the application
```bash
go run main.go
```

The server will start on `http://localhost:8080`

## API Usage

### Shorten a URL
```bash
curl -X POST http://localhost:8080/api/shorten \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/very/long/url"}'
```

Response:
```json
{
    "data": "Ab5x9pKm"
}
```

### Access shortened URL
Visit `http://localhost:8080/Ab5x9pKm` in your browser or:
```bash
curl -L http://localhost:8080/Ab5x9pKm
```

## Project Structure

- `main.go`: Application entry point and server configuration
- `api/api.go`: API handlers and URL shortening logic

## Technical Details

- Uses Chi router for HTTP routing
- In-memory storage (map) for URL mapping
- Implements secure random code generation
- Includes request logging and recovery middleware
- JSON response handling

## Limitations

- Data is stored in memory and will be lost when the server restarts
- No duplicate URL checking
- No URL expiration

## License

This project is part of the Rocketseat Go course materials.
