# Development Guide

This guide helps developers set up their environment and understand the codebase.

## Table of Contents

- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Development Workflow](#development-workflow)
- [Code Style](#code-style)
- [Component Development](#component-development)
- [Testing](#testing)
- [Debugging](#debugging)
- [Performance](#performance)

## Getting Started

### Prerequisites

- **Node.js:** v16.0.0 or higher (v18+ recommended)
- **Package Manager:** npm, yarn, or pnpm
- **Code Editor:** VS Code recommended (with extensions)
- **Git:** For version control

### Recommended VS Code Extensions

- ESLint
- Prettier - Code formatter
- TypeScript Vue Plugin (Volar)
- Tailwind CSS IntelliSense
- GitLens
- Auto Rename Tag
- Path Intellisense

### Initial Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Xcoconut114514/Hacker-Retreat.git
   cd Hacker-Retreat
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start development server:**
   ```bash
   npm run dev
   ```

4. **Open in browser:**
   Navigate to `http://localhost:3000`

### Environment Setup

Create a `.env` file in the root directory:

```env
# Development
VITE_PORT=3000

# API Keys (if needed)
GEMINI_API_KEY=your_api_key_here

# API Endpoints
VITE_API_ENDPOINT=http://localhost:8080/api
```

## Project Structure

```
Hacker-Retreat/
├── src/                      # Source code
│   ├── components/           # React components
│   │   ├── Logo.tsx         # Logo component
│   │   └── GradientOrb.tsx  # Gradient orb animation
│   ├── App.tsx              # Main app component
│   ├── index.tsx            # Entry point
│   └── types.ts             # TypeScript type definitions
├── public/                   # Static assets
│   ├── bg.png               # Background image
│   └── logo.png             # Logo image
├── docs/                     # Documentation
├── examples/                 # Code examples
├── config/                   # Configuration files
├── docker/                   # Docker setup
├── index.html               # HTML template
├── vite.config.ts           # Vite configuration
├── tsconfig.json            # TypeScript config
├── package.json             # Dependencies
└── README.md                # Main documentation
```

### Key Files

- **`src/App.tsx`**: Main application component containing all UI logic
- **`src/index.tsx`**: React application entry point
- **`src/types.ts`**: TypeScript type definitions and interfaces
- **`vite.config.ts`**: Vite build tool configuration
- **`tsconfig.json`**: TypeScript compiler options

## Development Workflow

### 1. Starting Development

```bash
# Start dev server with hot reload
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

### 2. Making Changes

1. **Create a new branch:**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes**

3. **Test locally:**
   ```bash
   npm run build
   npm run preview
   ```

4. **Commit changes:**
   ```bash
   git add .
   git commit -m "Add: description of changes"
   ```

5. **Push to GitHub:**
   ```bash
   git push origin feature/your-feature-name
   ```

### 3. Development Tips

- **Hot Module Replacement (HMR):** Vite provides instant feedback on changes
- **TypeScript:** Use strict typing for better code quality
- **Component Isolation:** Test components independently
- **Browser DevTools:** Use React DevTools for debugging

## Code Style

### TypeScript Guidelines

```typescript
// Use explicit types for function parameters and return values
const calculateTotal = (price: number, quantity: number): number => {
  return price * quantity;
};

// Use interfaces for object shapes
interface SocialLink {
  name: string;
  url: string;
  icon: React.ReactNode;
}

// Use type aliases for unions and primitives
type Theme = 'light' | 'dark';
type ID = string | number;

// Avoid 'any' type - use 'unknown' if type is truly unknown
const parseJson = (json: string): unknown => {
  return JSON.parse(json);
};
```

### React Best Practices

```typescript
// Use functional components
const MyComponent: React.FC<Props> = ({ title, description }) => {
  return (
    <div>
      <h1>{title}</h1>
      <p>{description}</p>
    </div>
  );
};

// Use hooks for state and side effects
import { useState, useEffect } from 'react';

const Counter: React.FC = () => {
  const [count, setCount] = useState(0);

  useEffect(() => {
    document.title = `Count: ${count}`;
  }, [count]);

  return <button onClick={() => setCount(count + 1)}>{count}</button>;
};

// Extract reusable logic into custom hooks
const useWindowSize = () => {
  const [size, setSize] = useState({ width: 0, height: 0 });

  useEffect(() => {
    const handleResize = () => {
      setSize({ width: window.innerWidth, height: window.innerHeight });
    };

    window.addEventListener('resize', handleResize);
    handleResize();

    return () => window.removeEventListener('resize', handleResize);
  }, []);

  return size;
};
```

### Styling with Tailwind

```tsx
// Use Tailwind utility classes
<div className="flex items-center justify-between p-4 bg-black text-white">
  <h1 className="text-2xl font-bold">Title</h1>
</div>

// Responsive design
<div className="w-full md:w-1/2 lg:w-1/3">
  Responsive width
</div>

// Hover and state variants
<button className="px-4 py-2 bg-blue-500 hover:bg-blue-600 active:bg-blue-700">
  Click me
</button>

// Group hover
<div className="group">
  <p className="text-gray-400 group-hover:text-white">Hover parent</p>
</div>
```

### Naming Conventions

- **Components:** PascalCase (e.g., `UserProfile.tsx`)
- **Hooks:** camelCase with `use` prefix (e.g., `useAuth.ts`)
- **Constants:** UPPER_SNAKE_CASE (e.g., `MAX_ITEMS`)
- **Variables/Functions:** camelCase (e.g., `getUserData`)
- **Interfaces/Types:** PascalCase (e.g., `UserProfile`)

## Component Development

### Creating a New Component

1. **Create component file:**
   ```bash
   touch src/components/MyComponent.tsx
   ```

2. **Component template:**
   ```typescript
   import React from 'react';

   interface MyComponentProps {
     title: string;
     description?: string;
     onClick?: () => void;
   }

   const MyComponent: React.FC<MyComponentProps> = ({
     title,
     description,
     onClick
   }) => {
     return (
       <div className="p-4 border rounded">
         <h2 className="text-xl font-bold">{title}</h2>
         {description && <p className="text-gray-600">{description}</p>}
         {onClick && (
           <button onClick={onClick} className="mt-2 px-4 py-2 bg-blue-500 text-white rounded">
             Click
           </button>
         )}
       </div>
     );
   };

   export default MyComponent;
   ```

3. **Import and use:**
   ```typescript
   import MyComponent from './components/MyComponent';

   function App() {
     return (
       <MyComponent
         title="Hello"
         description="This is a description"
         onClick={() => console.log('Clicked!')}
       />
     );
   }
   ```

### Component Patterns

**Container/Presentational Pattern:**

```typescript
// Presentational Component (UI only)
const UserCard: React.FC<{ user: User }> = ({ user }) => (
  <div className="card">
    <h3>{user.name}</h3>
    <p>{user.email}</p>
  </div>
);

// Container Component (logic)
const UserCardContainer: React.FC<{ userId: string }> = ({ userId }) => {
  const [user, setUser] = useState<User | null>(null);
  
  useEffect(() => {
    fetchUser(userId).then(setUser);
  }, [userId]);

  if (!user) return <div>Loading...</div>;
  return <UserCard user={user} />;
};
```

## Testing

### Manual Testing Checklist

- [ ] All links work correctly
- [ ] Responsive design (mobile, tablet, desktop)
- [ ] Browser compatibility (Chrome, Firefox, Safari, Edge)
- [ ] Images load correctly
- [ ] Animations are smooth
- [ ] No console errors
- [ ] Accessibility (keyboard navigation, screen readers)

### Performance Testing

```bash
# Build and analyze bundle size
npm run build

# Preview build
npm run preview

# Check with Lighthouse
# Open Chrome DevTools → Lighthouse → Generate Report
```

## Debugging

### React DevTools

1. Install [React Developer Tools](https://react.dev/learn/react-developer-tools)
2. Open browser DevTools
3. Navigate to "Components" or "Profiler" tab

### Common Issues

**Issue: Changes not reflecting**
```bash
# Clear Vite cache
rm -rf node_modules/.vite
npm run dev
```

**Issue: TypeScript errors**
```bash
# Check TypeScript
npx tsc --noEmit

# Fix automatically (if possible)
npx tsc --noEmit --watch
```

**Issue: Import errors**
```typescript
// Use path aliases
import Component from '@/components/Component';

// Instead of relative paths
import Component from '../../components/Component';
```

### Debugging Techniques

```typescript
// Console logging
console.log('Debug:', value);
console.table(arrayData);
console.dir(complexObject);

// Debugger statement
const myFunction = () => {
  debugger; // Execution will pause here
  // ... code
};

// React DevTools
// Use Components tab to inspect component props and state
```

## Performance

### Optimization Tips

1. **Lazy Loading:**
   ```typescript
   import { lazy, Suspense } from 'react';
   
   const HeavyComponent = lazy(() => import('./HeavyComponent'));
   
   function App() {
     return (
       <Suspense fallback={<div>Loading...</div>}>
         <HeavyComponent />
       </Suspense>
     );
   }
   ```

2. **Memoization:**
   ```typescript
   import { memo, useMemo, useCallback } from 'react';
   
   // Memo component to prevent unnecessary re-renders
   const ExpensiveComponent = memo(({ data }) => {
     return <div>{data}</div>;
   });
   
   // useMemo for expensive calculations
   const sortedData = useMemo(() => {
     return data.sort((a, b) => a.value - b.value);
   }, [data]);
   
   // useCallback for function references
   const handleClick = useCallback(() => {
     console.log('Clicked');
   }, []);
   ```

3. **Image Optimization:**
   ```html
   <!-- Use appropriate formats -->
   <img src="image.webp" alt="Description" />
   
   <!-- Lazy load images -->
   <img src="image.jpg" loading="lazy" alt="Description" />
   ```

### Bundle Analysis

```bash
# Install bundle analyzer
npm install --save-dev rollup-plugin-visualizer

# Add to vite.config.ts
import { visualizer } from 'rollup-plugin-visualizer';

export default defineConfig({
  plugins: [
    react(),
    visualizer({ open: true })
  ]
});

# Build and analyze
npm run build
```

## Resources

- [React Documentation](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Vite Guide](https://vitejs.dev/guide/)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [MDN Web Docs](https://developer.mozilla.org/)

## Getting Help

- Check existing [Issues](https://github.com/Xcoconut114514/Hacker-Retreat/issues)
- Join our [Telegram Group](https://t.me/+hcJ97ZnmLVZhNDQ1)
- Review the [Contributing Guide](../README.md#contributing-guide)
