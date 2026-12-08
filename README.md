# SlugNPlug — Club Website

**Interactive club website built with React, WebGL and Firebase**

SlugNPlug is a frontend project designed to present club activities, team members, event updates and past-event galleries through an interactive visual experience. It combines conventional web navigation with motion-driven interfaces, parallax effects and 3D rendering.

![React](https://img.shields.io/badge/React-18-149ECA?style=flat-square&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=flat-square&logo=vite&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-WebGL-222222?style=flat-square&logo=threedotjs)
![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black)

[![Live website](https://img.shields.io/badge/Live%20website-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://slugnplug.vercel.app/#)

**Live demo:** [slugnplug.vercel.app](https://slugnplug.vercel.app/#)

## Features

- Splash screen and client-side navigation.
- Interactive homepage with a pointer-responsive WebGL scene.
- Team presentation using animated cards and expandable content.
- Event updates with event information, coordinators and staff.
- Past-event gallery backed by Cloud Firestore.
- About page with scroll-based animations and a contact-link dock.
- Custom typography, reusable UI components and local 3D assets.

## Application routes

| Route | Page |
| --- | --- |
| `/` | Splash screen |
| `/home` | Club homepage |
| `/team` | Team members |
| `/update` | Event updates |
| `/gallery` | Previous events |
| `/about` | About the club |

## Architecture

```mermaid
flowchart LR
    VISITOR[Website visitor] --> APP[React and React Router]
    APP --> PAGES[Club pages]
    PAGES --> UI[Motion and UI components]
    PAGES --> WEBGL[Three.js and React Three Fiber]
    PAGES --> DATA[Firebase SDK]
    DATA --> DB[(Cloud Firestore)]
    WEBGL --> ASSETS[Local 3D assets]
```

| Layer | Technologies |
| --- | --- |
| Frontend | React 18, Vite 5, React Router 6 |
| Styling | Tailwind CSS, Chakra UI dependency, custom CSS |
| Animation | Framer Motion, React Scroll Parallax |
| 3D rendering | Three.js, React Three Fiber, Drei |
| Data | Firebase SDK, Cloud Firestore |
| Tooling | ESLint, PostCSS, npm |

## Local development

Prerequisites: Node.js compatible with Vite 5, npm, Git and a Firebase project.

```bash
git clone https://github.com/Jacob8817/SlugNPlug-Club-Website.git
cd SlugNPlug-Club-Website
npm ci
```

### Firebase configuration

The application imports `src/firebase.js`, which is intentionally ignored by Git. Create this local module and export the Firestore instance using your own Firebase web application configuration:

```javascript
import { initializeApp } from "firebase/app";
import { getFirestore } from "firebase/firestore";

const app = initializeApp({
  apiKey: import.meta.env.VITE_FIREBASE_API_KEY,
  authDomain: import.meta.env.VITE_FIREBASE_AUTH_DOMAIN,
  projectId: import.meta.env.VITE_FIREBASE_PROJECT_ID,
  appId: import.meta.env.VITE_FIREBASE_APP_ID,
});

export const db = getFirestore(app);
```

Set these variables in a root-level `.env.local` file using the values from your Firebase console. The variable names above are a suggested local configuration pattern for the missing module. Add other Firebase configuration fields if your project requires them. Never embed administrative credentials or service-account keys in client code.

The event pages expect these Firestore resources:

| Resource | Purpose |
| --- | --- |
| `Prev_Events` collection | Previous-event gallery |
| `EventCollection/EventData` document | Event updates |

Review the corresponding page components for their expected field structure and configure restrictive Firestore security rules.

### Start the development server

```bash
npm run dev
```

Open the URL printed by Vite (typically http://localhost:5173).

## Project structure

```text
SlugNPlug-Club-Website/
├── public/
│   └── model/            # glTF model, textures and binary assets
├── src/
│   ├── assets/           # Images, fonts and branding
│   ├── components/       # Navigation, layouts and animated scenes
│   │   └── ui/           # Reusable interactive components
│   ├── hooks/            # Shared React hooks
│   ├── lib/              # Utility functions
│   ├── pages/            # Application routes
│   └── App.jsx           # Routing and providers
├── package.json
└── vite.config.js
```

## Build and deployment

```bash
npm run lint
npm run build
npm run preview
```

The website is hosted on [Vercel](https://slugnplug.vercel.app/#). The production build is generated in `dist/`. Configure your static hosting provider to serve `index.html` for client-side routes. Ensure the Firebase configuration is present at build time and that Firestore access is appropriate for public website content.

## Project scope

This repository is a club website frontend. A working Firebase configuration and corresponding event records are required for the dynamic content. Review asset permissions and environment configuration before redistributing or deploying the site.
