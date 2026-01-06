# Usage Examples

This directory contains practical examples demonstrating how to use and customize the Hacker Retreat cover page.

## Examples Included

1. **Basic Usage** - Simple implementation
2. **Custom Components** - Creating new components
3. **Styling Examples** - Customizing the appearance
4. **Integration Examples** - Connecting to APIs

## Running Examples

Each example is self-contained and can be run by replacing the corresponding code in the main application.

## Example 1: Custom Social Link

```typescript
// Add a custom social media link
const customSocialLink = {
  name: 'Discord',
  url: 'https://discord.gg/your-server',
  icon: (
    <svg viewBox="0 0 24 24" fill="currentColor" className="w-8 h-8">
      <path d="M20.317 4.37a19.791 19.791 0 0 0-4.885-1.515a.074.074 0 0 0-.079.037c-.21.375-.444.864-.608 1.25a18.27 18.27 0 0 0-5.487 0a12.64 12.64 0 0 0-.617-1.25a.077.077 0 0 0-.079-.037A19.736 19.736 0 0 0 3.677 4.37a.07.07 0 0 0-.032.027C.533 9.046-.32 13.58.099 18.057a.082.082 0 0 0 .031.057a19.9 19.9 0 0 0 5.993 3.03a.078.078 0 0 0 .084-.028a14.09 14.09 0 0 0 1.226-1.994a.076.076 0 0 0-.041-.106a13.107 13.107 0 0 1-1.872-.892a.077.077 0 0 1-.008-.128a10.2 10.2 0 0 0 .372-.292a.074.074 0 0 1 .077-.01c3.928 1.793 8.18 1.793 12.062 0a.074.074 0 0 1 .078.01c.12.098.246.198.373.292a.077.077 0 0 1-.006.127a12.299 12.299 0 0 1-1.873.892a.077.077 0 0 0-.041.107c.36.698.772 1.362 1.225 1.993a.076.076 0 0 0 .084.028a19.839 19.839 0 0 0 6.002-3.03a.077.077 0 0 0 .032-.054c.5-5.177-.838-9.674-3.549-13.66a.061.061 0 0 0-.031-.03zM8.02 15.33c-1.183 0-2.157-1.085-2.157-2.419c0-1.333.956-2.419 2.157-2.419c1.21 0 2.176 1.096 2.157 2.42c0 1.333-.956 2.418-2.157 2.418zm7.975 0c-1.183 0-2.157-1.085-2.157-2.419c0-1.333.955-2.419 2.157-2.419c1.21 0 2.176 1.096 2.157 2.42c0 1.333-.946 2.418-2.157 2.418z"/>
    </svg>
  )
};

// Add to socialLinks array in App.tsx
const socialLinks = [
  // ... existing links
  customSocialLink
];
```

## Example 2: Custom Recruitment Button with Click Handler

```typescript
// Add click handlers to recruitment buttons
const RecruitmentButton = ({ btn, index }: { btn: any; index: number }) => {
  const handleClick = () => {
    // Track click event
    console.log(`Button clicked: ${btn.label}`);
    
    // Open a form or navigate
    window.open('https://forms.google.com/your-form-id', '_blank');
    
    // Or show a modal
    // setShowModal(true);
  };

  return (
    <div key={index} className="group relative flex items-center justify-end w-full md:w-auto">
      <div className="absolute right-0 top-full mt-4 md:mt-0 md:top-1/2 md:-translate-y-1/2 md:right-full md:mr-6 w-full md:w-72 p-4 bg-black/90 border border-gray-700 rounded-sm text-sm text-gray-300 opacity-0 invisible group-hover:opacity-100 group-hover:visible transition-all duration-300 z-50 pointer-events-none backdrop-blur-md shadow-[0_0_30px_rgba(0,0,0,0.5)]">
        <p className="mb-2 leading-relaxed">{btn.description}</p>
        <div className="flex items-center text-xs text-white font-semibold uppercase tracking-wider">
          <span className="mr-2">👉</span> {btn.actionText}
        </div>
      </div>

      <button 
        onClick={handleClick}
        className="w-full md:w-auto px-8 py-4 border border-gray-600 bg-black/40 text-white font-medium hover:bg-white hover:text-black hover:border-white transition-all duration-300 uppercase tracking-widest text-sm backdrop-blur-sm text-center md:text-right cursor-pointer"
      >
        {btn.label}
      </button>
    </div>
  );
};
```

## Example 3: Dynamic Content Loading

```typescript
import { useState, useEffect } from 'react';

interface EventData {
  title: string;
  location: string;
  date: string;
  topics: string[];
}

const App: React.FC = () => {
  const [eventData, setEventData] = useState<EventData | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Fetch event data from an API
    const fetchEventData = async () => {
      try {
        const response = await fetch('https://api.example.com/event-data');
        const data = await response.json();
        setEventData(data);
      } catch (error) {
        console.error('Failed to fetch event data:', error);
      } finally {
        setLoading(false);
      }
    };

    fetchEventData();
  }, []);

  if (loading) {
    return (
      <div className="min-h-screen flex items-center justify-center bg-black text-white">
        <div className="text-2xl">Loading event data...</div>
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-black text-white">
      <h1>{eventData?.title || 'Hacker Retreat'}</h1>
      <p>{eventData?.location || 'Chiang Mai'} · {eventData?.date || 'January–February 2026'}</p>
      {/* Rest of the component */}
    </div>
  );
};
```

## Example 4: Form Integration

```typescript
import { useState } from 'react';

const SponsorForm: React.FC = () => {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    company: '',
    message: ''
  });
  const [submitting, setSubmitting] = useState(false);
  const [submitted, setSubmitted] = useState(false);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setSubmitting(true);

    try {
      const response = await fetch('https://api.example.com/sponsor-request', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(formData)
      });

      if (response.ok) {
        setSubmitted(true);
        setFormData({ name: '', email: '', company: '', message: '' });
      }
    } catch (error) {
      console.error('Submission failed:', error);
      alert('Failed to submit. Please try again.');
    } finally {
      setSubmitting(false);
    }
  };

  if (submitted) {
    return (
      <div className="p-8 bg-green-500/10 border border-green-500 rounded">
        <h3 className="text-2xl font-bold text-green-500 mb-2">Thank You!</h3>
        <p className="text-gray-300">We'll be in touch soon.</p>
      </div>
    );
  }

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <div>
        <input
          type="text"
          placeholder="Name"
          value={formData.name}
          onChange={(e) => setFormData({ ...formData, name: e.target.value })}
          required
          className="w-full px-4 py-2 bg-black/50 border border-gray-600 text-white placeholder-gray-400 focus:border-white transition-colors"
        />
      </div>
      <div>
        <input
          type="email"
          placeholder="Email"
          value={formData.email}
          onChange={(e) => setFormData({ ...formData, email: e.target.value })}
          required
          className="w-full px-4 py-2 bg-black/50 border border-gray-600 text-white placeholder-gray-400 focus:border-white transition-colors"
        />
      </div>
      <div>
        <input
          type="text"
          placeholder="Company"
          value={formData.company}
          onChange={(e) => setFormData({ ...formData, company: e.target.value })}
          className="w-full px-4 py-2 bg-black/50 border border-gray-600 text-white placeholder-gray-400 focus:border-white transition-colors"
        />
      </div>
      <div>
        <textarea
          placeholder="Message"
          value={formData.message}
          onChange={(e) => setFormData({ ...formData, message: e.target.value })}
          rows={4}
          className="w-full px-4 py-2 bg-black/50 border border-gray-600 text-white placeholder-gray-400 focus:border-white transition-colors resize-none"
        />
      </div>
      <button
        type="submit"
        disabled={submitting}
        className="w-full px-8 py-4 bg-white text-black font-bold hover:bg-gray-200 transition-all disabled:opacity-50 disabled:cursor-not-allowed"
      >
        {submitting ? 'Submitting...' : 'Submit Sponsorship Request'}
      </button>
    </form>
  );
};
```

## Example 5: Animation Variants

```typescript
// Add entrance animations
const AnimatedSection: React.FC<{ children: React.ReactNode; delay?: number }> = ({ 
  children, 
  delay = 0 
}) => {
  const [isVisible, setIsVisible] = useState(false);

  useEffect(() => {
    const timer = setTimeout(() => {
      setIsVisible(true);
    }, delay);

    return () => clearTimeout(timer);
  }, [delay]);

  return (
    <div 
      className={`transition-all duration-1000 ${
        isVisible 
          ? 'opacity-100 translate-y-0' 
          : 'opacity-0 translate-y-10'
      }`}
    >
      {children}
    </div>
  );
};

// Usage
<AnimatedSection delay={200}>
  <h1>Hacker Retreat</h1>
</AnimatedSection>

<AnimatedSection delay={400}>
  <p>Description text</p>
</AnimatedSection>
```

## Example 6: Theme Switcher

```typescript
import { useState } from 'react';

type Theme = 'dark' | 'light';

const App: React.FC = () => {
  const [theme, setTheme] = useState<Theme>('dark');

  const toggleTheme = () => {
    setTheme(theme === 'dark' ? 'light' : 'dark');
  };

  const themeClasses = {
    dark: 'bg-black text-white',
    light: 'bg-white text-black'
  };

  return (
    <div className={`min-h-screen ${themeClasses[theme]}`}>
      <button
        onClick={toggleTheme}
        className="fixed top-4 right-4 px-4 py-2 border rounded"
      >
        {theme === 'dark' ? '☀️ Light' : '🌙 Dark'}
      </button>
      {/* Rest of the app */}
    </div>
  );
};
```

## Example 7: Analytics Integration

```typescript
// Google Analytics example
useEffect(() => {
  // Track page view
  if (typeof window !== 'undefined' && window.gtag) {
    window.gtag('config', 'GA_MEASUREMENT_ID', {
      page_path: window.location.pathname,
    });
  }
}, []);

// Track button clicks
const handleButtonClick = (label: string) => {
  // Google Analytics event
  if (typeof window !== 'undefined' && window.gtag) {
    window.gtag('event', 'click', {
      event_category: 'Recruitment',
      event_label: label,
    });
  }

  // Your click handling logic
  console.log(`Button clicked: ${label}`);
};
```

## Need More Examples?

Check the main [README.md](../README.md) for more information or create an issue to request specific examples.
