# Docker Configuration

This directory contains Docker configuration files for containerizing the Hacker Retreat application.

## Files

- **`Dockerfile`** (in project root): Multi-stage Docker build configuration
- **`nginx.conf`**: Nginx web server configuration for serving the static site
- **`docker-compose.yml`**: Docker Compose configuration for easy deployment

## Quick Start

### Using Docker

Build and run the container:

```bash
# Build the image
docker build -t hacker-retreat .

# Run the container
docker run -d -p 80:80 --name hacker-retreat hacker-retreat

# View logs
docker logs hacker-retreat

# Stop the container
docker stop hacker-retreat

# Remove the container
docker rm hacker-retreat
```

### Using Docker Compose

The easiest way to run the application:

```bash
# Start the service
docker-compose -f docker/docker-compose.yml up -d

# View logs
docker-compose -f docker/docker-compose.yml logs -f

# Stop the service
docker-compose -f docker/docker-compose.yml down
```

## Configuration

### Environment Variables

You can pass environment variables during build:

```bash
docker build \
  --build-arg NODE_ENV=production \
  -t hacker-retreat .
```

### Custom Port

Run on a different port:

```bash
# Using Docker
docker run -d -p 8080:80 --name hacker-retreat hacker-retreat

# Using Docker Compose (edit docker-compose.yml)
ports:
  - "8080:80"
```

### Volume Mounting (Development)

For development with live reload:

```dockerfile
# Create a development Dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "run", "dev"]
```

```bash
# Run with volume mount
docker run -d \
  -p 3000:3000 \
  -v $(pwd):/app \
  -v /app/node_modules \
  --name hacker-retreat-dev \
  hacker-retreat-dev
```

## Production Deployment

### Build Optimization

The Dockerfile uses multi-stage builds to:
- Reduce final image size
- Separate build dependencies from runtime
- Improve security by using minimal nginx:alpine base

### Nginx Configuration

The `nginx.conf` includes:
- **Gzip compression** for faster page loads
- **Security headers** (X-Frame-Options, CSP, etc.)
- **Cache control** for static assets
- **SPA routing** (serves index.html for all routes)

### Health Checks

The container includes health checks:
- Checks every 30 seconds
- Times out after 3 seconds
- Retries 3 times before marking unhealthy
- Allows 5 seconds startup time

## Advanced Usage

### Custom Nginx Configuration

Edit `docker/nginx.conf` to customize:
- Cache duration
- Security headers
- Compression settings
- Error pages

### SSL/TLS (HTTPS)

For HTTPS, use a reverse proxy like Traefik or nginx-proxy:

```yaml
# docker-compose.yml with Traefik
version: '3.8'

services:
  web:
    build: .
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.hacker-retreat.rule=Host(`your-domain.com`)"
      - "traefik.http.routers.hacker-retreat.entrypoints=websecure"
      - "traefik.http.routers.hacker-retreat.tls.certresolver=letsencrypt"
```

### Resource Limits

Limit container resources:

```bash
docker run -d \
  -p 80:80 \
  --memory="512m" \
  --cpus="0.5" \
  --name hacker-retreat \
  hacker-retreat
```

Or in docker-compose.yml:

```yaml
services:
  web:
    # ... other config
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M
```

## Troubleshooting

### Container won't start

Check logs:
```bash
docker logs hacker-retreat
```

### Permission issues

Ensure proper file permissions:
```bash
chmod -R 755 dist/
```

### Port already in use

Check what's using the port:
```bash
# Linux/Mac
lsof -i :80

# Windows
netstat -ano | findstr :80
```

Use a different port:
```bash
docker run -d -p 8080:80 hacker-retreat
```

### Build fails

Clear Docker cache:
```bash
docker build --no-cache -t hacker-retreat .
```

### Health check fails

Test manually:
```bash
docker exec hacker-retreat wget --quiet --tries=1 --spider http://localhost:80
```

## Best Practices

1. **Use specific versions** in Dockerfile (e.g., `node:18-alpine` not `node:latest`)
2. **Multi-stage builds** to reduce image size
3. **Non-root user** for security (already configured in nginx:alpine)
4. **Health checks** for container orchestration
5. **Environment variables** for configuration
6. **Volume mounts** for development
7. **Resource limits** in production

## Integration with CI/CD

### GitHub Actions Example

```yaml
name: Build and Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Build Docker image
        run: docker build -t hacker-retreat .
      
      - name: Push to registry
        run: |
          echo ${{ secrets.DOCKER_PASSWORD }} | docker login -u ${{ secrets.DOCKER_USERNAME }} --password-stdin
          docker tag hacker-retreat username/hacker-retreat:latest
          docker push username/hacker-retreat:latest
```

## Additional Resources

- [Docker Documentation](https://docs.docker.com/)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Best Practices for Dockerfile](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
