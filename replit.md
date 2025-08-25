# Overview

This is a TikTok-like short-form video sharing platform called "Tok India" built with React, Express.js, and PostgreSQL. The application features a full-stack architecture with a mobile-first design optimized for vertical video content. Users can view, like, comment on, and share videos through an intuitive TikTok-style interface with bottom navigation and vertical scrolling.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
The frontend is built with React 18 using TypeScript and follows a component-based architecture:

- **UI Framework**: Uses Radix UI components with shadcn/ui for consistent, accessible design
- **Styling**: Tailwind CSS with custom design tokens for TikTok-style theming (tok-red, tok-cyan, tok-dark colors)
- **State Management**: React Query (@tanstack/react-query) for server state management and caching
- **Routing**: Wouter for lightweight client-side routing
- **Build Tool**: Vite for fast development and optimized production builds

The app structure follows a mobile-first design with:
- Bottom navigation for main app sections (Home, Discover, Create, Inbox, Profile)
- Full-screen vertical video feed with swipe/scroll navigation
- Overlay action buttons for likes, comments, and sharing
- Modal-based comments interface

## Backend Architecture
The backend uses Express.js with TypeScript in an ESM module setup:

- **API Design**: RESTful API with endpoints for videos, users, comments, likes, and follows
- **Request Handling**: Express middleware for JSON parsing, CORS, and request logging
- **Error Handling**: Centralized error handling with proper HTTP status codes
- **Development**: Hot reload with tsx and custom Vite integration for SSR

Key API endpoints include:
- `/api/videos` - Video CRUD operations and feed
- `/api/videos/:id/comments` - Comment management
- `/api/users` - User profiles and social features
- `/api/videos/:id/like` - Like/unlike functionality

## Data Storage
The application uses PostgreSQL with Drizzle ORM for type-safe database operations:

- **Schema Design**: Relational schema with users, videos, comments, likes, and follows tables
- **ORM**: Drizzle ORM provides TypeScript-first database access with schema validation
- **Database Provider**: Neon Database (serverless PostgreSQL) via @neondatabase/serverless
- **Migrations**: Drizzle Kit for schema migrations and database management

The schema includes:
- Users table with social media profile fields (followers, following, verification)
- Videos table with metadata (views, likes, hashtags, music integration)
- Comments and likes with proper foreign key relationships
- Follow system for user connections

## External Dependencies

- **Database**: Neon Database (PostgreSQL) for data persistence
- **UI Components**: Radix UI primitives for accessible component foundation
- **Styling**: Tailwind CSS for utility-first styling with custom design system
- **Development**: Replit-specific tooling for development environment integration
- **Fonts**: Google Fonts integration (Inter, Architects Daughter, DM Sans, Fira Code, Geist Mono)
- **Icons**: Lucide React for consistent iconography
- **Form Handling**: React Hook Form with Zod validation for type-safe forms
- **Date Handling**: date-fns for date formatting and manipulation

The application is optimized for deployment on Replit with specific configurations for the development environment and build process.