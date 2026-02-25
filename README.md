# Golang Hello World Service

A simple Golang HTTP service using the Gin framework, designed to test GitLab CI/CD templates.

## Features

- Gin web framework
- Health check endpoint at `/health`
- Hello world endpoint at `/`
- Personalized greeting at `/hello/:name`
- Runs on port 2025

## Local Development

### Prerequisites

- Go 1.23 or higher
- Docker (optional)

### Running Locally

```bash
# Install dependencies
go mod download

# Run the service
go run main.go

# Or build and run
go build -o go-hello
./go-hello
```

The service will start on `http://localhost:2025`

### Testing Endpoints

```bash
# Health check
curl http://localhost:2025/health

# Hello world
curl http://localhost:2025/

# Personalized greeting
curl http://localhost:2025/hello/World
```

## Docker Build

```bash
# Build Docker image
docker build -t go-hello:latest .

# Run container
docker run -p 2025:2025 go-hello:latest
```

## CI/CD

This project uses the [gitlab-ci-templates](https://github.com/cdryzun/gitlab-ci-templates) for automated CI/CD pipelines.

The pipeline includes:
- Automated builds
- Unit tests
- Docker image building
- Multi-architecture support (AMD64/ARM64)

## License

MIT
