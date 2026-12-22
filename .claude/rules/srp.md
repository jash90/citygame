# Single Responsibility Principle (SRP)

Every module, class, and function has exactly one reason to change.

## Backend (NestJS + Prisma)

- One service = one domain entity. `UserService` handles users, not users + auth + notifications.
- Controllers handle HTTP mapping only — no business logic in controllers.
- Services own business logic. Repositories/Prisma calls live in the service or a dedicated repository.
- Keep files under 300 lines. If a service grows beyond that, extract a focused sub-service.

## Shared (`packages/shared`)

- One export = one concept. Don't bundle unrelated types in a single file.
- Group by domain (`user.types.ts`, `game.types.ts`), not by kind (`interfaces.ts`, `enums.ts`).
