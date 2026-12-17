# Repository Pattern

Keep persistence behind repositories, with one shared context when several repositories work together. Preserve the existing repository
contracts, classes, and `dependencies/` composition. Controllers orchestrate, services implement domain workflows and integrations, and
repositories own queries, transactions, record mapping, and persistence error translation.

Reuse existing repository contracts and adapters. When repositories already have a configured client, pass it directly.

## Drizzle Example

This example uses the `Item` read model from [model-pattern.md](model-pattern.md) and an existing `items` table with matching public
fields, including string-mode timestamps. Reuse one projection and the `itemFromRow` mapper across read and write results.

For new contracts, return `null` from a lookup when no row exists. Throw `NotFoundError` when an update that requires an existing row
matches nothing. The HTTP layer translates that error to 404. Preserve existing deletion semantics and error contracts.

```ts
// src/data/db/client.ts
import { drizzle } from 'drizzle-orm/node-postgres';
import { Pool } from 'pg';

const databaseUrl = process.env.DATABASE_URL;
if (!databaseUrl) {
  throw new Error('DATABASE_URL is required');
}

const pool = new Pool({ connectionString: databaseUrl });

/**
 * Shared Drizzle client for the application.
 */
export const db = drizzle({ client: pool });

/**
 * Configured client type for repositories and context.
 */
export type Db = typeof db;

/**
 * Releases the shared database pool during shutdown.
 */
export const closeDatabase = (): Promise<void> => pool.end();
```

```ts
// src/data/repositories/item.repository.ts
import { randomUUID } from 'node:crypto';
import { eq } from 'drizzle-orm';
import type { Item } from '../../models/entities/item.model.ts';
import type { ItemWriteDto } from '../../models/validation/item.validation.ts';
import { NotFoundError } from '../../utilities/errors.ts';
import type { Db } from '../db/client.ts';
import { items } from '../db/schema/item.schema.ts';
import { itemFromRow } from '../mappers/item.mapper.ts';

const publicItemColumns = {
  id: items.id,
  name: items.name,
  createdAt: items.createdAt,
  modifiedAt: items.modifiedAt,
};

/**
 * Persists item entities using the configured Drizzle client.
 */
export class ItemRepository {
  constructor(private readonly db: Db) {}

  /**
   * Finds an item by ID.
   * @param id Item identifier.
   * @returns The stored item or null if absent.
   * @throws When the query fails.
   */
  async findById(id: string): Promise<Item | null> {
    const [row] = await this.db.select(publicItemColumns).from(items).where(eq(items.id, id));

    return row ? itemFromRow(row) : null;
  }

  /**
   * Inserts an item and returns its public read model.
   * @param input Validated write input.
   * @returns The stored item.
   * @throws When the insert fails or returns no row.
   */
  async create(input: ItemWriteDto): Promise<Item> {
    try {
      const now = new Date().toISOString();
      const [saved] = await this.db
        .insert(items)
        .values({ id: randomUUID(), name: input.name, createdAt: now, modifiedAt: now })
        .returning(publicItemColumns);

      if (!saved) {
        throw new Error('Item insert returned no row');
      }

      return itemFromRow(saved);
    } catch (error) {
      throw new Error('Unable to save item', { cause: error });
    }
  }

  /**
   * Updates an existing item.
   * @param id Item identifier.
   * @param input Validated write input.
   * @returns The updated item.
   * @throws NotFoundError if no row matches, or a query error if the write fails.
   */
  async update(id: string, input: ItemWriteDto): Promise<Item> {
    const [updated] = await this.db
      .update(items)
      .set({ name: input.name, modifiedAt: new Date().toISOString() })
      .where(eq(items.id, id))
      .returning(publicItemColumns);

    if (!updated) {
      throw new NotFoundError('Item not found');
    }

    return itemFromRow(updated);
  }
}
```

```ts
// src/data/context.ts
import type { Db } from './db/client.ts';
import { ItemRepository } from './repositories/item.repository.ts';

/**
 * Provides repositories backed by one database client.
 */
export class RepositoryContext {
  readonly items: ItemRepository;

  constructor(database: Db) {
    this.items = new ItemRepository(database);
  }
}
```

```ts
// src/dependencies/app.dependencies.ts
import { RepositoryContext } from '../data/context.ts';
import { db } from '../data/db/client.ts';

/**
 * Shared repositories for application handlers.
 */
export const context = new RepositoryContext(db);
```

For simple CRUD, pass validated write inputs to the repository and explicitly select writable fields there. See the [controller
example](controller-pattern.md). Translate known constraint failures at the query boundary when the application distinguishes conflicts.
Preserve diagnostic causes for controlled logging and keep driver details out of public responses.

Use a service for workflows or external storage rather than moving datastore calls into a controller. Multi-row changes that form one
invariant belong in a transaction; cross-system work needs explicit failure/retry semantics. Consult
[storage-cleanup-pattern.md](storage-cleanup-pattern.md) only when the requested flow needs it.
