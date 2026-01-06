# Hacker Retreat

![Hacker Retreat Cover](public/logo.png)

## 项目简介 (Project Introduction)

Hacker Retreat is a collaborative experimental residency for AI builders, Web3 architects, researchers, bio-hackers, and creators. This repository contains the source code for the official Hacker Retreat event cover page, a modern web application built with React, TypeScript, and Vite.

**Event Details:**
- **Location:** Chiang Mai, Thailand
- **Time:** January–February 2026
- **Topics:** 
  - AI & Agentic Future
  - Web3 & Networked Civilization
  - Biohacking & Longevity

**Recruitment Opportunities:**
- Sponsor Recruitment
- Guest Speaker Recruitment
- Co-Builder Recruitment

## 快速开始 (Quick Start)

### Prerequisites
- Node.js (version 16 or higher)
- npm, yarn, or pnpm

### Installation

```bash
# Clone the repository
git clone https://github.com/Xcoconut114514/Hacker-Retreat.git

# Navigate to the project directory
cd Hacker-Retreat

# Install dependencies
npm install
# or
yarn install
# or
pnpm install
```

### Development

```bash
# Start the development server
npm run dev
# or
yarn dev
# or
pnpm dev
```

The application will be available at `http://localhost:3000`

### Build for Production

```bash
# Build the project
npm run build
# or
yarn build
# or
pnpm build
```

The production-ready files will be generated in the `dist` directory.

### Preview Production Build

```bash
# Preview the production build
npm run preview
# or
yarn preview
# or
pnpm preview
```

## 安装部署指南 (Installation and Deployment Guide)

### 最低系统要求 (Minimum System Requirements)

- **Operating System:** Windows 10+, macOS 10.15+, or Linux
- **Node.js:** v16.0.0 or higher
- **RAM:** 2GB minimum, 4GB recommended
- **Disk Space:** 500MB free space
- **Browser:** Modern browsers (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+)

### 一步步部署指南 (Step-by-Step Deployment Guide)

#### Option 1: Deploy to Vercel

1. Fork this repository to your GitHub account
2. Go to [Vercel](https://vercel.com)
3. Click "New Project"
4. Import your forked repository
5. Configure the project:
   - Framework Preset: Vite
   - Build Command: `npm run build`
   - Output Directory: `dist`
6. Click "Deploy"

#### Option 2: Deploy to Netlify

1. Fork this repository to your GitHub account
2. Go to [Netlify](https://netlify.com)
3. Click "Add new site" > "Import an existing project"
4. Connect to your Git provider and select the repository
5. Configure build settings:
   - Build command: `npm run build`
   - Publish directory: `dist`
6. Click "Deploy site"

#### Option 3: Deploy to GitHub Pages

```bash
# Install gh-pages
npm install --save-dev gh-pages

# Add deploy script to package.json
# "deploy": "vite build && gh-pages -d dist"

# Deploy
npm run deploy
```

#### Option 4: Self-Hosted Deployment

1. Build the project:
   ```bash
   npm run build
   ```

2. Upload the contents of the `dist` directory to your web server

3. Configure your web server (nginx example):
   ```nginx
   server {
       listen 80;
       server_name your-domain.com;
       root /path/to/dist;
       index index.html;

       location / {
           try_files $uri $uri/ /index.html;
       }
   }
   ```

### 环境变量配置 (Environment Variable Configuration)

Create a `.env` file in the root directory:

```env
# Gemini API Key (if using AI features)
GEMINI_API_KEY=your_api_key_here

# Development server port (optional)
VITE_PORT=3000

# API endpoint (if needed)
VITE_API_ENDPOINT=https://api.example.com
```

**Note:** The `.env` file should not be committed to version control. Add it to `.gitignore`.

### 常见问题解答 (FAQ)

#### Q: The development server won't start
**A:** Make sure you have the correct Node.js version installed (v16+). Try deleting `node_modules` and `package-lock.json`, then run `npm install` again.

#### Q: Build fails with TypeScript errors
**A:** Ensure all dependencies are properly installed. Run `npm install` and try building again. Check that your TypeScript version is compatible.

#### Q: Images are not loading
**A:** Make sure all images are placed in the `public` directory. Vite automatically serves files from this directory.

#### Q: How do I customize the content?
**A:** Edit the `src/App.tsx` file to modify the page content, including social links, recruitment buttons, and event details.

#### Q: The page doesn't display correctly on mobile
**A:** The design is responsive and should work on all screen sizes. Make sure you're testing with a modern browser. Clear your browser cache if you're experiencing issues.

#### Q: How do I add new pages?
**A:** This is a single-page application. To add routing, you'll need to install React Router:
```bash
npm install react-router-dom
```

## 使用示例 (Usage Examples)

### Customizing Social Links

Edit the `socialLinks` array in `src/App.tsx`:

```typescript
const socialLinks = [
  {
    name: 'Custom Link',
    url: 'https://example.com',
    icon: <YourIconComponent />
  },
  // ... more links
];
```

### Customizing Recruitment Buttons

Edit the `recruitmentButtons` array in `src/App.tsx`:

```typescript
const recruitmentButtons = [
  {
    label: 'Your Button Label',
    description: 'Your description text',
    actionText: 'Call to Action'
  },
  // ... more buttons
];
```

### Styling Customization

The project uses Tailwind CSS. You can customize styles by:

1. Modifying inline classes in `src/App.tsx`
2. Adding custom styles in `index.html` `<style>` section
3. Configuring Tailwind in a `tailwind.config.js` file

## API文档 (API Documentation)

This is a static frontend application and does not expose any APIs. However, if you need to integrate with backend services:

### Integration Points

The application can be extended to integrate with:
- Event registration APIs
- Payment processing for sponsorships
- CRM systems for tracking applications
- Email services for notifications

Example integration in `src/App.tsx`:

```typescript
const handleSponsorClick = async () => {
  const response = await fetch('https://api.example.com/sponsor', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ interest: 'sponsorship' })
  });
  // Handle response
};
```

## 贡献指南 (Contributing Guide)

We welcome contributions from the community! Here's how you can help:

### How to Contribute

1. **Fork the Repository**
   - Click the "Fork" button at the top right of this page

2. **Clone Your Fork**
   ```bash
   git clone https://github.com/your-username/Hacker-Retreat.git
   cd Hacker-Retreat
   ```

3. **Create a Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

4. **Make Your Changes**
   - Follow the existing code style
   - Test your changes thoroughly
   - Add comments for complex logic

5. **Commit Your Changes**
   ```bash
   git add .
   git commit -m "Add: your descriptive commit message"
   ```

6. **Push to Your Fork**
   ```bash
   git push origin feature/your-feature-name
   ```

7. **Create a Pull Request**
   - Go to the original repository
   - Click "New Pull Request"
   - Select your fork and branch
   - Describe your changes in detail

### Code Style Guidelines

- Use TypeScript for all new code
- Follow React best practices and hooks guidelines
- Use functional components over class components
- Keep components small and focused
- Write descriptive variable and function names
- Add comments for complex logic
- Ensure responsive design for all screen sizes

### Commit Message Convention

- `Add:` for new features
- `Fix:` for bug fixes
- `Update:` for updates to existing features
- `Refactor:` for code refactoring
- `Docs:` for documentation changes
- `Style:` for formatting changes

### Reporting Issues

Found a bug or have a suggestion? Please create an issue:

1. Go to the [Issues](https://github.com/Xcoconut114514/Hacker-Retreat/issues) page
2. Click "New Issue"
3. Provide a clear title and description
4. Include steps to reproduce (for bugs)
5. Add screenshots if applicable

## 项目结构 (Project Structure)

```
Hacker-Retreat/
├── README.md              # Project documentation
├── LICENSE                # MIT License
├── package.json           # Project dependencies and scripts
├── tsconfig.json          # TypeScript configuration
├── vite.config.ts         # Vite configuration
├── index.html             # HTML entry point
├── docs/                  # Additional documentation
│   ├── deployment.md      # Detailed deployment guide
│   └── development.md     # Development guide
├── src/                   # Source code
│   ├── App.tsx            # Main application component
│   ├── index.tsx          # Application entry point
│   ├── types.ts           # TypeScript type definitions
│   └── components/        # React components
│       ├── Logo.tsx       # Logo component
│       └── GradientOrb.tsx # Gradient orb component
├── public/                # Static assets
│   ├── bg.png             # Background image
│   └── logo.png           # Logo image
├── examples/              # Usage examples
├── config/                # Configuration files
├── docker/                # Docker configuration
└── dist/                  # Production build (generated)
```

## 技术栈 (Technology Stack)

- **Frontend Framework:** React 19.2.3
- **Language:** TypeScript 5.8.2
- **Build Tool:** Vite 6.2.0
- **Styling:** Tailwind CSS (CDN)
- **Fonts:** Inter, Silkscreen (Google Fonts)

## 许可证信息 (License)

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

### What this means:
- ✅ You can use this code for commercial purposes
- ✅ You can modify and distribute the code
- ✅ You can use this code privately
- ✅ You must include the license and copyright notice

## 联系方式 (Contact)

- **Instagram:** [@uniclub_1968](https://www.instagram.com/uniclub_1968)
- **Telegram:** [Join our group](https://t.me/+hcJ97ZnmLVZhNDQ1)
- **X (Twitter):** [@SolarArk_2048](https://x.com/SolarArk_2048)
- **Luma:** [View events](https://luma.com/user/webpsy)
- **Concept Document:** [Google Slides](https://docs.google.com/presentation/d/18hqGIXaT9Nyma8GhTiMR7kpm7l0HqL5uxIbRzEARCe0/edit)

## 致谢 (Acknowledgments)

Thank you to all contributors and supporters of Hacker Retreat!

---

**Sponsor opportunities now open** | Chiang Mai · January–February 2026
