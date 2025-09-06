# Moodle Custom Theme Project

A modern custom theme for Moodle built with Node.js technologies, featuring a decoupled architecture with Docker-based local development.

## Project Overview

This organization contains a complete Moodle theming solution that modernizes the Moodle experience through:

- **Custom Theme**: Built with Next.js for a modern, responsive user interface
- **API Layer**: NestJS-powered web service that consumes and serves Moodle APIs
- **Containerized Development**: Docker-based Moodle instance for seamless local development

## Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   moodle-theme  │    │ moodle-webservice│    │  moodle-docker  │
│    (Next.js)    │◄──►│    (NestJS)      │◄──►│    (Docker)     │
│   Frontend UI   │    │   API Gateway    │    │ Moodle Instance │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

### Repository Structure

- **`moodle-docker`**: Dockerized Moodle instance for local development
- **`moodle-webservice`**: NestJS backend service that interfaces with Moodle APIs
- **`moodle-theme`**: Next.js frontend application providing the custom theme UI

## Local Development Setup

### Prerequisites

- Docker and Docker Compose
- Node.js (LTS version recommended)
- Git

### 1. Setup Moodle Instance

Clone and start the Moodle Docker environment:

```bash
git clone [moodle-docker-repo-url]
cd moodle-docker

# And then follow the setup instructions in the moodle-docker repository
```

### 2. Configure Moodle Web Services

**Critical Setup Step**: You must enable web services in Moodle and create an API token:

1. Access your local Moodle instance (typically `http://localhost:8000`)
2. Login as admin
3. Navigate to: **Site Administration → Advanced Features**
4. Enable "Enable web services" checkbox
5. Navigate to: **Site Administration → Server → Web Services → External Services**
6. Create a new external service or use an existing one
7. Navigate to: **Site Administration → Server → Web Services → Manage Tokens**
8. Create a token for your service
9. **Save this token** - you'll need it for the web service configuration

### 3. Setup Backend Service

Clone and configure the NestJS web service:

```bash
git clone [moodle-webservice-repo-url]
cd moodle-webservice
npm install
# Configure environment variables with your Moodle URL and token
cp .env.example .env
# Edit .env with your Moodle instance details and API token
npm run dev
```

### 4. Setup Frontend Theme

Clone and start the Next.js theme:

```bash
git clone [moodle-theme-repo-url]
cd moodle-theme
npm install
# Configure environment variables to connect to the web service
cp .env.example .env
# Edit .env with your web service URL
npm run dev
```

## Development Workflow

1. Start Moodle Docker instance
2. Ensure web services are enabled and token is configured
3. Start the NestJS web service
4. Start the Next.js theme development server
5. Begin development with live reloading on both frontend and backend

## Important Notes

- **Web Services**: Always ensure Moodle web services are enabled and properly configured with valid tokens
- **CORS**: Configure CORS settings in Moodle if needed for local development
- **API Documentation**: Refer to individual repository documentation for specific API endpoints and theme customization options

## Contributing

Each repository contains its own contribution guidelines. Please refer to the individual README files for specific development and contribution instructions.

---

_This project aims to modernize the Moodle experience while maintaining compatibility with the core Moodle functionality._
