# Testing

All backend services use **[Jest](https://jestjs.io/)** for tests. Don't add other test frameworks (Mocha, Vitest, etc.), so every service is tested the same way and CI can run them all.

## Setup

Copy the setup from `webshop-service`:

- **Dev dependencies:** `jest`, `ts-jest`, `@types/jest`, and `supertest` for testing HTTP routes
- **`jest.config.js`:** copy it as-is. It's already set up for ESM and TypeScript. 
- **`test` script in `package.json`:**

  ```json
  "test": "node --experimental-vm-modules --no-warnings=ExperimentalWarning node_modules/jest/bin/jest.js"
  ```

  The `--experimental-vm-modules` flag is required. We use ESM (import/export), and Jest needs this flag to support that.

## Where tests go

- Put tests in a `tests/` folder in the service, following the same layout as `src/`
- Name test files `*.test.ts`
- Add a docstring at the top of each test file and above each `describe`

```
webshop-service/
├── src/services/OrderService.ts
└── tests/services/OrderService.test.ts
```

## Example

```ts
/**
 * Unit tests for the product routes.
 *
 * @module tests/routes/products
 */
import { describe, it, expect } from '@jest/globals';
import request from 'supertest';
import { app } from '../../src/app.js';

/** Tests for fetching a printed product. */
describe('GET /products/:id', () => {
  it('returns the custom mug', async () => {
    const res = await request(app).get('/products/mug-01');
    expect(res.status).toBe(200);
  });
});
```

## Running tests

- **Locally:** run `npm test` inside the service folder
- **In CI:** tests run automatically on every PR into `develop` and `master`. CI runs `npm test` in any service whose `tests/` folder has test files.
