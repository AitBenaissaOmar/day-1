## Testing
- Every new exported function or NestJS provider must have a corresponding `.spec.ts` file
- Use Jest (NestJS default) — do not swap in another test runner
- Test files live next to the source file
- 
## Never do this
- Never run an install command (`npm install`, `pnpm add`, etc.) without first asking and listing exactly which package(s) and why
- Never delete or overwrite an existing file without showing the diff first
- Never introduce a new state-management library, ORM, or testing framework not already in package.json without asking

## Allways do this
- Always ask for clarification if you are unsure about the requirements or implementation details
- Always run tests localy to ensure that tests pass before submitting a PR
- Always run `npm run lint` to ensure that code is formatted correctly before submitting a PR
