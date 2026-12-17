# Controller Pattern

Keep controllers readable: consume validated inputs, call repositories or services, and shape HTTP responses. These connected examples use
arrow functions and the shared `context`. Preserve local `try/catch` mappings when the repository already requires them; Express 5 can
forward unexpected async failures automatically.

## Connected Item Handlers

Each route validates its configured request sections together. Handlers consume parsed values from `response.locals.validated` using
named schema-derived types. These items are shared within the allowed group. Tenant-scoped resources also need the authorization checks
described below.

```ts
// src/controllers/item.controller.ts
import type { RequestHandler } from 'express';
import { context } from '../dependencies/app.dependencies.ts';
import type { ItemPath, ItemPutDto, ItemWriteDto } from '../models/validation/item.validation.ts';
import { NotFoundError, ValidationError } from '../utilities/errors.ts';
import { StatusCode } from '../utilities/status-code.ts';

/**
 * GET /v1/items/:itemId
 * Returns the item selected by the validated path.
 */
export const getItemByIdHandler: RequestHandler = async (_request, response) => {
  const { itemId }: ItemPath = response.locals.validated.params;
  const item = await context.items.findById(itemId);

  if (!item) {
    throw new NotFoundError('Item not found');
  }

  response.status(StatusCode.OK).json(item);
};

/**
 * POST /v1/items
 * Creates an item and returns its location.
 */
export const createItemHandler: RequestHandler = async (_request, response) => {
  const body: ItemWriteDto = response.locals.validated.body;
  const item = await context.items.create(body);

  response.location(`/v1/items/${item.id}`).status(StatusCode.CREATED).json(item);
};

/**
 * PUT /v1/items/:itemId
 * Updates the item selected by the validated path.
 */
export const updateItemHandler: RequestHandler = async (_request, response) => {
  const { itemId }: ItemPath = response.locals.validated.params;
  const body: ItemPutDto = response.locals.validated.body;

  if (itemId !== body.id) {
    throw new ValidationError('Item ID does not match the path');
  }

  await context.items.update(itemId, body);

  response.status(StatusCode.NO_CONTENT).end();
};
```

The global error handler maps `NotFoundError` to 404. Preserve controller-local mappings when an existing API uses them.

For tenant-scoped routes, resolve permission for the selected tenant from verified identity and trusted policy before calling resource
repositories or returning data. Pass the authorized tenant to the repository and constrain the query by tenant and resource together.
Apply the same boundary to lists, counts, creates, and mutations.

## Reading Shared Request Context

When a controller needs middleware-added identity, annotate its request with the shared type from
[middleware-pattern.md](middleware-pattern.md). Keep the handler declaration simple:

```ts
// src/controllers/current-user.controller.ts
import type { RequestHandler } from 'express';
import type { AuthenticatedRequest } from '../models/authenticated-request.ts';
import { AuthenticationError } from '../utilities/errors.ts';
import { StatusCode } from '../utilities/status-code.ts';

/**
 * Returns the verified caller’s identifier.
 */
export const getCurrentUserHandler: RequestHandler = async (request: AuthenticatedRequest, response) => {
  const user = request.user;
  if (!user) {
    throw new AuthenticationError('Authentication required');
  }

  response.status(StatusCode.OK).json({ id: user.sub });
};
```

Mount this handler after `authorize()` in the existing router. The shared type does not authenticate callers, so check absent identity.
Use the existing validation pipeline for body, path, and query values. Keep the shared request extension focused on identity.
