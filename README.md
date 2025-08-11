
# Docker-based Web Security Testing Environment

This project provides a simple setup for running the OWASP Juice Shop web application inside a Docker container. Juice Shop is an intentionally vulnerable web app used to practice common web security vulnerabilities.

## Features
- Easy setup with Docker and Docker Compose
- Runs OWASP Juice Shop on port 3000
- Ideal for practicing vulnerability exploitation in an isolated environment

## Requirements
- Docker installed on your system
- Docker Compose installed

## How to Run

1. Clone this repository:
```bash
git clone https://github.com/yourusername/docker-web-security-setup.git
cd docker-web-security-setup
```

2. Start the Juice Shop container:
```bash
docker-compose up -d
```

3. Open your browser and go to:
```
http://localhost:3000
```

4. Start exploring vulnerabilities and practicing security testing!

## How to Stop

```bash
docker-compose down
```

---

Feel free to customize or extend this setup with other vulnerable apps or security tools.
