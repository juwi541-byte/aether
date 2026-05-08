# Aether

A modern, scalable monorepo project structure.

## Directory Structure

```
AETHER/
├── apps/
│   ├── web/
│   ├── mobile/
│   └── admin/
│
├── services/
│   ├── auth/
│   ├── feed/
│   ├── messaging/
│   ├── streaming/
│   ├── ai-engine/
│   └── moderation/
│
├── packages/
│   ├── ui/
│   ├── motion/
│   ├── holographic-effects/
│   └── shared/
│
├── infrastructure/
│   ├── docker/
│   ├── nginx/
│   └── deployment/
│
└── docs/
```

### Directories

- **apps/**: Frontend and admin applications
  - `web/`: Web application
  - `mobile/`: Mobile application
  - `admin/`: Admin dashboard

- **services/**: Microservices
  - `auth/`: Authentication service
  - `feed/`: Feed service
  - `messaging/`: Messaging service
  - `streaming/`: Streaming service
  - `ai-engine/`: AI engine service
  - `moderation/`: Content moderation service

- **packages/**: Shared libraries and packages
  - `ui/`: UI components library
  - `motion/`: Motion/animation library
  - `holographic-effects/`: Holographic effects library
  - `shared/`: Shared utilities

- **infrastructure/**: DevOps and infrastructure configuration
  - `docker/`: Docker configuration
  - `nginx/`: Nginx configuration
  - `deployment/`: Deployment scripts

- **docs/**: Documentation
