# SearXNG Quick Setup

## Option 1: Docker Compose (Recommended)

```bash
# Start SearXNG
docker compose up -d

# Check it's running
docker compose ps

# Test
curl "http://localhost:8080/search?q=test&format=json" | head -50

# Open in browser
open http://localhost:8080
```

## Option 2: Single Docker Command

```bash
docker run -d --name searxng -p 8080:8080 \
  -e SEARXNG_BASE_URL=http://localhost:8080/ \
  searxng/searxng:latest
```

## Option 3: Public Instance (No Setup)

```bash
# Use public instance
export SEARXNG_URL=https://searx.be

# Test
curl "$SEARXNG_URL/search?q=test&format=json" | head -50
```

More public instances: https://searx.space

## Configure for Slack Agent

```bash
# Add to .env
echo "SEARXNG_URL=http://localhost:8080" >> /Users/harry.wang/Ai/slack-vision-agent/.env

# Or for public instance
echo "SEARXNG_URL=https://searx.be" >> /Users/harry.wang/Ai/slack-vision-agent/.env
```

## Useful Commands

```bash
# View logs
docker compose logs -f

# Stop
docker compose down

# Restart
docker compose restart

# Remove container
docker compose down -v
docker rm -f searxng  # If using single command
```
