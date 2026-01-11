# Project 001 - Habib DevOps Gallery (Docker)

Photography analogy:
- index.html = RAW content
- Dockerfile = Lightroom preset/export recipe
- Docker image = exported JPEG
- container = live gallery link (running website)

Run locally:
- Build: docker build -t habib-gallery .
- Run:   docker run --rm -p 8080:80 habib-gallery
- View:  http://localhost:8080
