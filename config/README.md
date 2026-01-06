# Environment Configuration Examples

This directory contains example configuration files for different environments.

## Files Overview

- **`.env.example`**: Example environment variables file
- **`vite.config.example.ts`**: Extended Vite configuration examples
- **`nginx.example.conf`**: Example Nginx configuration for production

## Usage

### Environment Variables

Copy `.env.example` to `.env` and fill in your values:

```bash
cp config/.env.example .env
```

Edit `.env` with your specific values:

```env
# API Configuration
VITE_API_ENDPOINT=https://api.yourdomain.com
GEMINI_API_KEY=your_actual_api_key_here

# Development
VITE_PORT=3000

# Feature Flags
VITE_ENABLE_ANALYTICS=true
VITE_ENABLE_FORMS=false
```

### Available Environment Variables

#### Required (None by default)

This project doesn't require any environment variables to run basic functionality.

#### Optional

- **`VITE_PORT`**: Development server port (default: 3000)
- **`GEMINI_API_KEY`**: API key for Gemini AI integration (if using AI features)
- **`VITE_API_ENDPOINT`**: Backend API endpoint URL
- **`VITE_GA_TRACKING_ID`**: Google Analytics tracking ID
- **`VITE_ENABLE_ANALYTICS`**: Enable/disable analytics (true/false)
- **`VITE_SENTRY_DSN`**: Sentry error tracking DSN

### Security Notes

⚠️ **Important:**
- Never commit `.env` files to version control
- Use different values for development, staging, and production
- Rotate API keys regularly
- Only prefix public variables with `VITE_`
- Server-side secrets should not be in Vite env vars

### Accessing Environment Variables

In your code:

```typescript
// Vite exposes env variables on import.meta.env
const apiEndpoint = import.meta.env.VITE_API_ENDPOINT;
const apiKey = import.meta.env.GEMINI_API_KEY;

// Check if variable is defined
if (import.meta.env.VITE_ENABLE_ANALYTICS === 'true') {
  // Initialize analytics
}

// TypeScript type safety (add to vite-env.d.ts)
interface ImportMetaEnv {
  readonly VITE_API_ENDPOINT: string;
  readonly GEMINI_API_KEY: string;
  readonly VITE_PORT: string;
}

interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

## Configuration Examples

### Development Environment

```env
# .env.development
NODE_ENV=development
VITE_PORT=3000
VITE_API_ENDPOINT=http://localhost:8080/api
VITE_ENABLE_ANALYTICS=false
```

### Staging Environment

```env
# .env.staging
NODE_ENV=staging
VITE_API_ENDPOINT=https://staging-api.yourdomain.com
VITE_ENABLE_ANALYTICS=true
VITE_GA_TRACKING_ID=UA-STAGING-ID
```

### Production Environment

```env
# .env.production
NODE_ENV=production
VITE_API_ENDPOINT=https://api.yourdomain.com
VITE_ENABLE_ANALYTICS=true
VITE_GA_TRACKING_ID=UA-PRODUCTION-ID
VITE_SENTRY_DSN=https://your-sentry-dsn@sentry.io/project-id
```

## Platform-Specific Configuration

### Vercel

Add environment variables in Vercel dashboard:
1. Go to Project Settings → Environment Variables
2. Add each variable with appropriate scope (Production/Preview/Development)

### Netlify

Add in Netlify dashboard:
1. Site settings → Build & deploy → Environment
2. Add variables

Or use `netlify.toml`:

```toml
[build.environment]
  VITE_API_ENDPOINT = "https://api.yourdomain.com"

[context.production.environment]
  VITE_ENABLE_ANALYTICS = "true"

[context.deploy-preview.environment]
  VITE_ENABLE_ANALYTICS = "false"
```

### GitHub Actions

```yaml
env:
  VITE_API_ENDPOINT: ${{ secrets.API_ENDPOINT }}
  GEMINI_API_KEY: ${{ secrets.GEMINI_API_KEY }}
```

### Docker

```bash
# Build with build args
docker build --build-arg VITE_API_ENDPOINT=https://api.yourdomain.com -t hacker-retreat .

# Run with env vars
docker run -e VITE_API_ENDPOINT=https://api.yourdomain.com hacker-retreat
```

Or in docker-compose.yml:

```yaml
services:
  web:
    build:
      context: .
      args:
        - VITE_API_ENDPOINT=${VITE_API_ENDPOINT}
    environment:
      - NODE_ENV=production
```

## Troubleshooting

### Environment variable not available

1. Make sure it's prefixed with `VITE_`
2. Restart the dev server after adding new variables
3. Check the variable is in your `.env` file
4. Verify the `.env` file is in the project root

### Different values in development vs production

Use environment-specific files:
- `.env.development` - loaded in dev mode
- `.env.production` - loaded in production build
- `.env.local` - local overrides (not committed)

### TypeScript errors with env variables

Add type definitions in `src/vite-env.d.ts`:

```typescript
/// <reference types="vite/client" />

interface ImportMetaEnv {
  readonly VITE_API_ENDPOINT: string;
  // add more variables here
}

interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

## Best Practices

1. **Never commit secrets**: Add `.env` to `.gitignore`
2. **Use `.env.example`**: Document required variables
3. **Validate variables**: Check for required vars on app start
4. **Use different values**: Different keys for dev/staging/prod
5. **Prefix correctly**: Use `VITE_` for client-side variables only
6. **Type your env**: Add TypeScript definitions
7. **Document everything**: Explain what each variable does

## Additional Resources

- [Vite Environment Variables](https://vitejs.dev/guide/env-and-mode.html)
- [Environment Variables Best Practices](https://12factor.net/config)
