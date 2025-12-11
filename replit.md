# LearnLink Educational Platform

## Overview

LearnLink is a modern educational technology platform that connects students with verified tutors. Built as a full-stack web application, it features a React-based frontend with TypeScript, an Express.js backend, and PostgreSQL database integration. The platform offers a comprehensive multi-page website with user registration, contact forms, and detailed information about the platform's services, revenue model, and growth opportunities.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter for client-side routing
- **UI Framework**: shadcn/ui components built on Radix UI primitives
- **Styling**: Tailwind CSS with custom design tokens and CSS variables
- **State Management**: TanStack Query (React Query) for server state management
- **Form Handling**: React Hook Form with Zod validation
- **Build Tool**: Vite with development hot reload and production optimization

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **API Design**: RESTful API endpoints for registration and contact forms
- **Error Handling**: Centralized error middleware with proper HTTP status codes
- **Development**: Hot reload with tsx for development server

### Data Layer
- **Database**: PostgreSQL with Neon serverless database
- **ORM**: Drizzle ORM for type-safe database operations
- **Schema Management**: Drizzle Kit for migrations and schema synchronization
- **Validation**: Zod schemas for runtime type validation
- **Storage Strategy**: In-memory storage fallback with interface-based design for easy database integration

### UI/UX Design System
- **Component Library**: Custom components based on shadcn/ui and Radix UI
- **Typography**: Inter font family for modern, readable text
- **Color Scheme**: Neutral base with primary blue, secondary teal, and accent orange
- **Responsive Design**: Mobile-first approach with Tailwind breakpoints
- **Dark Mode**: CSS variables architecture ready for theme switching

### Application Structure
- **Monorepo Layout**: Client, server, and shared code in organized directories
- **Shared Types**: Common TypeScript interfaces and Zod schemas
- **Asset Management**: Centralized assets directory with Vite optimization
- **Configuration**: TypeScript path mapping for clean imports

## External Dependencies

### Core Framework Dependencies
- **React Ecosystem**: React 18, React DOM, React Hook Form, TanStack Query
- **UI Components**: Radix UI primitives for accessible components
- **Styling**: Tailwind CSS, class-variance-authority for component variants
- **Icons**: Lucide React for consistent iconography, React Icons for social media

### Backend Dependencies
- **Server**: Express.js with TypeScript support
- **Database**: Drizzle ORM, @neondatabase/serverless for PostgreSQL
- **Validation**: Zod for schema validation and type safety
- **Session Management**: connect-pg-simple for PostgreSQL session storage

### Development Tools
- **Build**: Vite for frontend, esbuild for backend bundling
- **TypeScript**: Full type safety across frontend and backend
- **Development**: tsx for TypeScript execution, hot reload capabilities
- **Code Quality**: PostCSS with Autoprefixer for CSS processing

### Third-Party Services
- **Database Hosting**: Neon serverless PostgreSQL
- **Image Assets**: Unsplash for stock photography
- **Fonts**: Google Fonts (Inter family)
- **Deployment**: Replit-optimized configuration with development banner