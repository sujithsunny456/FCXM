# Project Structure

## Overview
This is a React-based frontend application for the Focal CXM Job Seeker platform.

## Folder Layout
```
/
├── public/               # Static assets (favicon, index.html, logos)
├── src/
│   ├── assets/           # Images, fonts, and brand assets
│   ├── components/       # Reusable UI components
│   │   └── [ComponentName]/
│   │       ├── index.jsx
│   │       └── [ComponentName].module.css
│   ├── pages/            # Top-level route pages
│   ├── hooks/            # Custom React hooks
│   ├── services/         # API calls and data fetching logic
│   ├── context/          # React context providers
│   ├── utils/            # Helper functions and constants
│   ├── App.jsx           # Root component and routing
│   └── main.jsx          # Entry point
├── .kiro/
│   └── steering/         # Kiro AI steering rules
├── package.json
└── vite.config.js        # Or CRA config if using Create React App
```

## Conventions
- One component per folder with co-located CSS Module
- Pages map 1:1 to routes
- Services handle all external API communication — no fetch/axios calls inside components
- Context is used for global state (auth, user profile); local state stays in components
