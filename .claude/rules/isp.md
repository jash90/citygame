# Interface Segregation Principle (ISP)

No client should depend on interfaces it does not use.

## Backend (NestJS + Prisma)

- Separate DTOs per operation: `CreateUserDto`, `UpdateUserDto`, `UserResponseDto` — never one DTO for all.
- API endpoints return only the data the client needs — don't expose the full Prisma model.
- Controller methods accept only the parameters they use.

## Shared (`packages/shared`)

- Export granular types, not monolithic barrel files.
- If a mobile client only needs `GamePin` type, it shouldn't import the entire `game.types.ts` with admin-only types.

## Rules kept from trimmed sections

- Context providers should be scoped — don't put all app state into one provider.
