# Open/Closed Principle (OCP)

Software entities are open for extension, closed for modification.

## Backend (NestJS + Prisma)

- Extend behavior with NestJS decorators, guards, interceptors, and pipes — don't modify existing controllers.
- Add new strategy/handler classes instead of growing if/else or switch chains.
- Use Prisma middleware or NestJS interceptors for cross-cutting concerns (audit logs, soft deletes).
- New game mechanics = new module, not modifications to existing game service.

## Configuration

- Feature variations through config/env, not code branches.
- New environments = new `.env` file, not if/else on `NODE_ENV`.

## Rules kept from trimmed sections

- Extend components through props and composition — don't fork base components.
