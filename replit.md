# For My Baby - Anniversary Surprise

## Overview

A bespoke, romantic web application designed as a personalized digital anniversary gift. The app features a "Magic Word" login system, floating heart animations, and multiple interactive sections including a love letter zone, music player, photo gallery, and daily reminders. The aesthetic is soft and romantic with a pink/white color palette and handwritten-style typography.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 19 with TypeScript
- **Build Tool**: Vite for development and production builds
- **Styling**: Tailwind CSS v4 with custom theme variables, using shadcn/ui component library (New York style)
- **Animation**: Framer Motion for smooth transitions and ambient effects
- **State Management**: React useState for local state, TanStack React Query for server state
- **Typography**: Google Fonts (Inter for body text, Dancing Script for romantic headings)

### Backend Architecture
- **Runtime**: Node.js with Express.js
- **Language**: TypeScript compiled with tsx for development, esbuild for production
- **API Pattern**: RESTful routes prefixed with `/api`
- **Server Structure**: Modular with separate files for routes, storage, and static serving

### Data Storage
- **ORM**: Drizzle ORM with PostgreSQL dialect
- **Schema Location**: `shared/schema.ts` for shared type definitions
- **Storage Interface**: Abstract `IStorage` interface with in-memory implementation (`MemStorage`) for development
- **Session Storage**: connect-pg-simple available for PostgreSQL session storage

### Project Structure
```
├── client/           # Frontend React application
│   ├── src/
│   │   ├── components/   # React components including shadcn/ui
│   │   ├── hooks/        # Custom React hooks
│   │   ├── lib/          # Utilities and query client
│   │   ├── pages/        # Page components
│   │   └── types.ts      # Frontend type definitions
├── server/           # Backend Express application
│   ├── index.ts      # Server entry point
│   ├── routes.ts     # API route definitions
│   ├── storage.ts    # Data storage interface
│   └── vite.ts       # Vite dev server integration
├── shared/           # Shared code between client and server
│   └── schema.ts     # Database schema and types
└── migrations/       # Drizzle database migrations
```

### Build System
- Development uses Vite dev server with HMR proxied through Express
- Production build compiles client with Vite and server with esbuild
- Server dependencies are selectively bundled to reduce cold start times

## External Dependencies

### Core Services
- **PostgreSQL**: Primary database (configured via `DATABASE_URL` environment variable)
- **Drizzle Kit**: Database migrations and schema management (`npm run db:push`)

### Third-Party Libraries
- **shadcn/ui**: Pre-built accessible UI components based on Radix UI primitives
- **Framer Motion**: Animation library for transitions and effects
- **canvas-confetti**: Confetti effects for celebratory moments
- **TanStack React Query**: Server state management and caching

### Replit-Specific Integrations
- `@replit/vite-plugin-runtime-error-modal`: Development error overlay
- `@replit/vite-plugin-cartographer`: Development tooling (dev only)
- `@replit/vite-plugin-dev-banner`: Development banner (dev only)
- Custom `vite-plugin-meta-images`: Updates OpenGraph meta tags with Replit deployment URL