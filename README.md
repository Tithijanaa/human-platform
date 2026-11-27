# Human Platform

An AI-driven professional collaboration ecosystem built as a TypeScript monorepo.

[![Turborepo](https://img.shields.io/badge/Turborepo-2-EF4444?logo=turborepo)](https://turbo.build/) [![React Native](https://img.shields.io/badge/React%20Native-Mobile-20232a?logo=react)](https://reactnative.dev/) [![NestJS](https://img.shields.io/badge/NestJS-Backend-e0234e?logo=nestjs)](https://nestjs.com/) [![Prisma](https://img.shields.io/badge/Prisma-ORM-2d3748?logo=prisma)](https://www.prisma.io/) [![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169e1?logo=postgresql)](https://www.postgresql.org/)

## Overview

Human Platform brings together mobile experiences, web portals, backend services, shared packages, and database tooling in one scalable workspace. The architecture is designed for professional collaboration between people, experts, organizations, and platform administrators.

The repository demonstrates how to organize a multi-application product with shared types, reusable UI, authentication, API services, data access, and operational tooling.

## Architecture

```text
apps/          Client applications and portals
services/      Backend APIs and asynchronous services
packages/      Shared UI, types, validation, config, and utilities
database/      Prisma schema, migrations, and seed data
infrastructure Docker and local development configuration
docs/          Architecture notes and engineering standards
```

## Highlights

- Type-safe monorepo architecture with Turborepo
- React Native mobile foundation for iOS and Android
- NestJS service layer with Prisma data access
- Shared TypeScript contracts and validation packages
- PostgreSQL persistence and migration workflow
- Docker-oriented local development
- Separate application, service, and platform concerns

## Tech stack

- TypeScript, React, and React Native
- NestJS and Prisma
- PostgreSQL
- Turborepo and pnpm
- Docker Compose
- Zod and shared package conventions

## Getting started

Prerequisites: Node.js, pnpm, and Docker.

```bash
pnpm install
cp .env.example .env
pnpm prisma:generate
pnpm dev
```

Review the environment examples in the repository and add only local development values. Never commit credentials or production secrets.

## Available scripts

```bash
pnpm dev                 # Run development tasks across the workspace
pnpm build               # Build applications and services
pnpm test                # Run tests
pnpm lint                # Run lint checks
pnpm prisma:generate     # Generate the Prisma client
pnpm prisma:migrate:dev  # Apply local database migrations
pnpm db:seed             # Seed development data
```

## Why this project matters

Human Platform showcases system design, monorepo organization, backend architecture, cross-platform product development, and the discipline required to keep shared code consistent across multiple clients.

## Status

Active architecture and product-development project.

## License

See the repository for licensing details.
