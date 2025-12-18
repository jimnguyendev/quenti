# Quenti

## Project Overview

Quenti is an open-source alternative to Quizlet, built as a monorepo using **Turborepo**. It is a modern web application designed for creating and studying flashcards and other educational tools.

### Tech Stack

*   **Framework:** [Next.js](https://nextjs.org) (App Router & Pages Router likely mixed, verified `next.config.mjs`)
*   **Language:** TypeScript
*   **Package Manager:** [Bun](https://bun.sh)
*   **Monorepo Tool:** [Turborepo](https://turbo.build)
*   **Database:** MySQL (primary), ClickHouse (analytics)
*   **ORM:** [Prisma](https://prisma.io) (and potentially [Drizzle](https://orm.drizzle.team) as seen in `packages/drizzle`)
*   **API:** [tRPC](https://trpc.io)
*   **Authentication:** [NextAuth.js](https://next-auth.js.org)
*   **UI Component Library:** [Chakra UI](https://chakra-ui.com)
*   **State Management:** [Zustand](https://github.com/pmndrs/zustand)
*   **Styling:** Tailwind CSS (configured in `apps/next`) & Chakra UI

### Architecture

The project is structured as a monorepo with the following key workspaces:

*   **`apps/`**: Contains the application entry points.
    *   `next`: The main Quenti web application (`@quenti/next`).
    *   `cdn`: Likely a worker or service for asset delivery.
    *   `website`: (Currently empty).
*   **`packages/`**: Shared libraries and utilities.
    *   `auth`: Authentication logic and NextAuth configuration.
    *   `components`: Shared React/Chakra UI components.
    *   `core`: Core business logic (evaluators, generators).
    *   `cortex`: AI/ML related logic (classification, distractors).
    *   `prisma`: Prisma schema and client configuration.
    *   `trpc`: tRPC router and procedure definitions.
    *   `emails`: Email templates and sending logic (Resend).
    *   `lib`: General utility functions.

## Building and Running

### Prerequisites

*   **Node.js:** >= 18.x
*   **Bun:** (Required for package management)
*   **Docker:** Recommended for running the local database.

### Setup

1.  **Install dependencies:**
    ```bash
    bun i
    ```

2.  **Environment Variables:**
    *   Copy `.env.example` to `.env`.
    *   Generate secrets for `NEXTAUTH_SECRET` and `QUENTI_ENCRYPTION_KEY`.
    *   Configure `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` for authentication.

3.  **Database:**
    *   Start the local MySQL database:
        ```bash
        docker-compose -f docker-compose.mysql.yml up -d
        ```
    *   Push the schema to the database:
        ```bash
        bun prisma db:push
        ```

### Development Commands

*   **Start Development Server:**
    ```bash
    bun dev
    ```
    This command runs `turbo dev --scope "@quenti/next"`, starting the main Next.js app at `http://localhost:3000`.

*   **Build for Production:**
    ```bash
    bun run build
    ```

*   **Database Management:**
    *   Generate Prisma Client: `bun run db:generate`
    *   Push Schema Changes: `bun run db:push`
    *   Seed Database: `bun run db:setup`
    *   Prisma Studio: `bun run db:studio`

*   **Linting & Formatting:**
    *   Lint: `bun run lint`
    *   Format: `bun run format`

## Development Conventions

*   **Monorepo Structure:** Code should be modularized into `packages/` whenever possible to be shared across apps.
*   **Type Safety:** The project relies heavily on TypeScript and tRPC for end-to-end type safety. Ensure all new procedures and components are strictly typed.
*   **Component Library:** Use the shared components in `packages/components` (Chakra UI based) to maintain UI consistency.
*   **Database Access:** Database operations are primarily handled via Prisma. Ensure schema changes are reflected in `packages/prisma/schema.prisma`.
*   **Styling:** The project seems to be transitioning or using a hybrid of Chakra UI and Tailwind CSS. Check existing components for preferred styling methods.
