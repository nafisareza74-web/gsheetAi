# BlogPost AI Generator

## Overview

A full-stack web application for generating professional blog articles using AI. The application provides multiple input methods (single titles, CSV uploads, Google Sheets integration) and allows users to generate engaging, SEO-optimized content with customizable prompts and word counts. Built with a modern React frontend and Express.js backend, featuring secure API key management and comprehensive usage tracking.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
The client-side application is built with React 18 and TypeScript, utilizing a component-based architecture with the following key design decisions:

- **UI Framework**: Shadcn/ui components built on Radix UI primitives for accessibility and consistency
- **Styling**: Tailwind CSS with CSS variables for theming support and dark mode compatibility
- **State Management**: TanStack Query (React Query) for server state management and caching
- **Routing**: Wouter for lightweight client-side routing
- **Build Tool**: Vite for fast development and optimized production builds

The frontend follows a modular component structure with clear separation between UI components, business logic hooks, and utility functions. Path aliases are configured for clean imports.

### Backend Architecture
The server-side application uses Express.js with TypeScript in a RESTful architecture:

- **Framework**: Express.js with middleware for JSON parsing, CORS, and request logging
- **Database ORM**: Drizzle ORM for type-safe database operations
- **Authentication**: Replit Auth integration with OpenID Connect for secure user management
- **Session Management**: Express sessions with PostgreSQL storage for persistence
- **File Handling**: Multer middleware for CSV file uploads with validation
- **API Design**: RESTful endpoints with consistent error handling and response formats

### Data Storage Solutions
The application uses PostgreSQL as the primary database with Neon serverless hosting:

- **Database**: PostgreSQL with connection pooling via Neon serverless
- **Schema Management**: Drizzle Kit for migrations and schema evolution
- **Tables**: Users, API keys, preferences, generated articles, usage statistics, and sessions
- **Relationships**: Foreign key constraints with cascade deletes for data integrity

### Authentication and Authorization
Security is implemented through multiple layers:

- **User Authentication**: Replit Auth with OpenID Connect protocol
- **Session Management**: Secure HTTP-only cookies with PostgreSQL session store
- **API Key Storage**: Encrypted storage of user OpenAI API keys
- **Route Protection**: Middleware-based authentication for protected endpoints
- **Environment Security**: Environment variable validation for sensitive configuration

### External Service Integrations
The application integrates with several external services:

- **OpenAI API**: GPT-5 model integration for article generation with error handling and rate limiting
- **Google Sheets**: Public sheet reading via CSV export URLs for batch processing
- **CSV Processing**: Custom parser for handling various CSV formats and edge cases
- **File Storage**: In-memory file processing with size and type validation

Key architectural benefits include:
- **Scalability**: Stateless design with session persistence allows horizontal scaling
- **Security**: Encrypted API key storage and secure authentication prevent unauthorized access
- **Performance**: Query caching and optimized database queries reduce response times
- **Maintainability**: TypeScript throughout the stack ensures type safety and better developer experience
- **Flexibility**: Modular service architecture allows easy feature additions and modifications

## External Dependencies

- **@neondatabase/serverless**: Serverless PostgreSQL database hosting and connection management
- **OpenAI API**: GPT-5 language model for content generation
- **Replit Auth**: Authentication service with OpenID Connect integration
- **Shadcn/ui & Radix UI**: Accessible UI component library built on React primitives
- **TanStack Query**: Server state management and caching for React applications
- **Drizzle ORM**: Type-safe database ORM for PostgreSQL operations
- **Google Sheets API**: Public sheet access via CSV export for batch processing
- **Tailwind CSS**: Utility-first CSS framework for responsive design
- **Vite**: Modern build tool for fast development and optimized production builds