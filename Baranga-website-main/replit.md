# Civic-Header - Barangay Portal

## Overview

This is a Barangay (village-level government) Information, Advertisement, and Online Services Website built for public use in the Philippines. The application provides a civic portal for community announcements, government transparency, online service requests, and local business directories. It follows a modern, responsive design using blue and neutral government-inspired colors.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight React router)
- **Styling**: Tailwind CSS with shadcn/ui component library (New York style variant)
- **State Management**: TanStack React Query for server state
- **Build Tool**: Vite with hot module replacement
- **UI Components**: Radix UI primitives with custom styling through class-variance-authority

### Backend Architecture
- **Runtime**: Node.js with Express 5
- **Language**: TypeScript with ESM modules
- **API Pattern**: RESTful endpoints prefixed with `/api`
- **Development**: tsx for TypeScript execution, Vite middleware for HMR

### Data Storage
- **ORM**: Drizzle ORM with PostgreSQL dialect
- **Schema Location**: `shared/schema.ts` - shared between frontend and backend
- **Migrations**: Drizzle Kit with migrations output to `./migrations`
- **Current Storage**: In-memory storage implementation (`MemStorage` class) as default, designed to be replaced with database storage

### Project Structure
```
client/           # React frontend application
  src/
    components/ui/  # shadcn/ui components
    pages/          # Page components
    hooks/          # Custom React hooks
    lib/            # Utilities and query client
server/           # Express backend
  routes.ts       # API route definitions
  storage.ts      # Data access layer interface
  static.ts       # Static file serving
shared/           # Shared types and schemas
  schema.ts       # Drizzle schema definitions
```

### Key Design Decisions
1. **Monorepo Structure**: Client and server share types through the `shared` directory, ensuring type safety across the stack
2. **Component Library**: shadcn/ui provides accessible, customizable components that can be modified directly in source
3. **API Layer**: Clean separation with storage interface pattern allows swapping between in-memory and database implementations
4. **Build System**: Custom esbuild configuration bundles server dependencies to optimize cold start times

## External Dependencies

### Database
- **PostgreSQL**: Required for production (configured via `DATABASE_URL` environment variable)
- **Drizzle ORM**: Type-safe database queries with Zod schema validation

### UI Framework
- **Radix UI**: Complete set of accessible primitives (dialog, dropdown, tabs, etc.)
- **Tailwind CSS**: Utility-first CSS with custom theme configuration
- **Lucide React**: Icon library

### Session Management
- **connect-pg-simple**: PostgreSQL session store for Express
- **express-session**: Session middleware

### Development Tools
- **Vite**: Development server with HMR
- **Replit Plugins**: Dev banner, cartographer, and runtime error overlay for Replit environment