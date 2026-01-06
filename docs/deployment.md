# Deployment Guide

This guide provides detailed instructions for deploying the Hacker Retreat cover page to various platforms.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Platform-Specific Guides](#platform-specific-guides)
  - [Vercel](#vercel)
  - [Netlify](#netlify)
  - [GitHub Pages](#github-pages)
  - [Self-Hosted](#self-hosted)
  - [Docker](#docker)
- [Post-Deployment](#post-deployment)
- [Troubleshooting](#troubleshooting)

## Prerequisites

Before deploying, ensure you have:

- Built the project locally at least once (`npm run build`)
- Tested the production build (`npm run preview`)
- Committed all changes to Git
- Access to your deployment platform account

## Platform-Specific Guides

### Vercel

Vercel provides the simplest deployment experience for Vite applications.

**Via GitHub Integration:**

1. Push your code to a GitHub repository
2. Go to [vercel.com](https://vercel.com)
3. Click "New Project"
4. Import your GitHub repository
5. Vercel automatically detects Vite settings:
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Install Command: `npm install`
6. Add environment variables (if needed)
7. Click "Deploy"

**Via CLI:**

```bash
# Install Vercel CLI
npm install -g vercel

# Login to Vercel
vercel login

# Deploy
vercel

# Deploy to production
vercel --prod
```

**Custom Domain:**

1. Go to your project settings in Vercel
2. Navigate to "Domains"
3. Add your custom domain
4. Update your DNS records as instructed

### Netlify

Netlify is another excellent option for static site hosting.

**Via GitHub Integration:**

1. Push your code to GitHub
2. Go to [netlify.com](https://netlify.com)
3. Click "Add new site" → "Import an existing project"
4. Authenticate with GitHub and select your repository
5. Configure build settings:
   ```
   Build command: npm run build
   Publish directory: dist
   ```
6. Click "Deploy site"

**Via CLI:**

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login
netlify login

# Initialize and deploy
netlify init

# Manual deploy
netlify deploy

# Deploy to production
netlify deploy --prod
```

**Custom Domain:**

1. Go to "Domain settings" in Netlify dashboard
2. Click "Add custom domain"
3. Follow the DNS configuration instructions

### GitHub Pages

GitHub Pages is ideal for open-source projects.

**Setup:**

1. Install gh-pages:
   ```bash
   npm install --save-dev gh-pages
   ```

2. Add to `package.json`:
   ```json
   {
     "scripts": {
       "deploy": "vite build && gh-pages -d dist"
     },
     "homepage": "https://username.github.io/repository-name"
   }
   ```

3. Update `vite.config.ts`:
   ```typescript
   export default defineConfig({
     base: '/repository-name/',
     // ... other config
   });
   ```

4. Deploy:
   ```bash
   npm run deploy
   ```

5. Enable GitHub Pages:
   - Go to repository Settings → Pages
   - Source: Select `gh-pages` branch
   - Click Save

**Custom Domain:**

1. Add a `CNAME` file to the `public` directory with your domain
2. Configure your DNS to point to GitHub Pages:
   ```
   Type: CNAME
   Name: www (or @)
   Value: username.github.io
   ```

### Self-Hosted

For full control, deploy to your own server.

**Build and Transfer:**

```bash
# Build the project
npm run build

# Transfer to server (example with scp)
scp -r dist/* user@your-server.com:/var/www/hacker-retreat/
```

**Nginx Configuration:**

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name your-domain.com www.your-domain.com;

    root /var/www/hacker-retreat;
    index index.html;

    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript application/javascript application/xml+rss application/json;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache static assets
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
}
```

**Apache Configuration:**

```apache
<VirtualHost *:80>
    ServerName your-domain.com
    DocumentRoot /var/www/hacker-retreat

    <Directory /var/www/hacker-retreat>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
        
        # Enable rewrite
        RewriteEngine On
        RewriteBase /
        RewriteRule ^index\.html$ - [L]
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteCond %{REQUEST_FILENAME} !-d
        RewriteRule . /index.html [L]
    </Directory>

    # Enable compression
    <IfModule mod_deflate.c>
        AddOutputFilterByType DEFLATE text/html text/plain text/xml text/css text/javascript application/javascript application/json
    </IfModule>

    # Cache static assets
    <IfModule mod_expires.c>
        ExpiresActive On
        ExpiresByType image/jpg "access plus 1 year"
        ExpiresByType image/jpeg "access plus 1 year"
        ExpiresByType image/png "access plus 1 year"
        ExpiresByType text/css "access plus 1 month"
        ExpiresByType application/javascript "access plus 1 month"
    </IfModule>
</VirtualHost>
```

### Docker

For containerized deployment, use the provided Docker configuration.

**Using Docker:**

```bash
# Build the image
docker build -t hacker-retreat .

# Run the container
docker run -d -p 80:80 --name hacker-retreat hacker-retreat

# Stop the container
docker stop hacker-retreat

# Remove the container
docker rm hacker-retreat
```

**Using Docker Compose:**

```bash
# Start services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

## Post-Deployment

### Verification Checklist

- [ ] Homepage loads correctly
- [ ] All images are visible
- [ ] Social media links work
- [ ] Responsive design works on mobile
- [ ] Page loads quickly (< 3 seconds)
- [ ] No console errors
- [ ] HTTPS is enabled (for production)
- [ ] Custom domain resolves correctly

### Performance Optimization

1. **Enable CDN:** Use a CDN like Cloudflare to cache static assets globally

2. **Image Optimization:** Optimize images before deployment
   ```bash
   npm install -g sharp-cli
   sharp -i public/bg.png -o public/bg.png --webp
   ```

3. **Enable Compression:** Ensure gzip/brotli compression is enabled on your server

4. **Monitor Performance:** Use tools like:
   - Google PageSpeed Insights
   - WebPageTest
   - Lighthouse

### Security

1. **HTTPS:** Always use HTTPS in production
2. **Security Headers:** Configure CSP, HSTS, and other headers
3. **Dependencies:** Regularly update dependencies
4. **Monitoring:** Set up uptime monitoring

## Troubleshooting

### Build Fails

**Issue:** Build command fails with errors

**Solutions:**
- Ensure Node.js version is 16+
- Delete `node_modules` and reinstall: `rm -rf node_modules && npm install`
- Clear npm cache: `npm cache clean --force`
- Check for TypeScript errors: `npm run build`

### Blank Page After Deploy

**Issue:** Deployed site shows a blank page

**Solutions:**
- Check browser console for errors
- Verify `base` path in `vite.config.ts` matches deployment path
- Ensure all assets are in `public` directory
- Check server logs for 404 errors

### Images Not Loading

**Issue:** Images return 404 errors

**Solutions:**
- Verify images are in `public` directory
- Check file paths are correct (case-sensitive)
- Ensure build process copies public directory
- Check server is serving static files correctly

### Routing Issues

**Issue:** Direct navigation to routes returns 404

**Solutions:**
- Configure server to serve `index.html` for all routes
- For nginx: `try_files $uri $uri/ /index.html;`
- For Apache: Enable `.htaccess` with rewrite rules

### Environment Variables Not Working

**Issue:** Environment variables are undefined

**Solutions:**
- Ensure variables are prefixed with `VITE_`
- Set variables in deployment platform settings
- Rebuild after changing environment variables
- Check variables are accessed correctly: `import.meta.env.VITE_VAR_NAME`

### Performance Issues

**Issue:** Site loads slowly

**Solutions:**
- Enable compression on server
- Optimize images
- Use a CDN
- Enable browser caching
- Minimize CSS/JS (done automatically by Vite)

## Need Help?

If you encounter issues not covered here:

1. Check the [main README](../README.md) FAQ section
2. Search [GitHub Issues](https://github.com/Xcoconut114514/Hacker-Retreat/issues)
3. Create a new issue with:
   - Deployment platform
   - Error messages
   - Steps to reproduce
   - Screenshots if applicable
