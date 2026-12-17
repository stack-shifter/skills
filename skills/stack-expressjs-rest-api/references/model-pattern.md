# Model Pattern

Keep the repository's model layout and Zod import style. These examples use Zod 4 and separate public read models, validated write DTOs,
and database rows. Use descriptive PascalCase type aliases for new model shapes.

```ts
// src/models/entities/item.model.ts
/**
 * Public item read model returned by the repository.
 */
export type Item = {
  id: string;
  name: string;
  createdAt: string;
  modifiedAt: string;
};
```

```ts
// src/models/validation/item.validation.ts
import { z } from 'zod';

export const itemPathSchema = z.object({
  itemId: z.uuid(),
});

export const itemQuerySchema = z.object({
  limit: z.coerce.number().int().positive().max(100).default(20),
  cursor: z.string().min(1).optional(),
});

export const itemWriteDtoSchema = z.object({
  name: z.string().trim().min(1, 'Enter a name.').max(128, 'Use at most 128 characters.'),
});

export const itemPutDtoSchema = itemWriteDtoSchema.extend({
  id: z.uuid(),
});

export type ItemPath = z.output<typeof itemPathSchema>;
export type ItemQuery = z.output<typeof itemQuerySchema>;
export type ItemWriteDto = z.output<typeof itemWriteDtoSchema>;
export type ItemPutDto = z.output<typeof itemPutDtoSchema>;
```

The repository receives the validated write DTO and returns a public read model. Put shared row transformations in `data/mappers/` and
select public fields explicitly so adding a database column cannot change the API response.

```ts
// src/data/mappers/item.mapper.ts
import type { Item } from '../../models/entities/item.model.ts';
import type { items } from '../db/schema/item.schema.ts';

type ItemRow = Pick<typeof items.$inferSelect, keyof Item>;

/**
 * Maps stored fields to the public item read model.
 */
export const itemFromRow = (row: ItemRow): Item => ({
  id: row.id,
  name: row.name,
  createdAt: row.createdAt,
  modifiedAt: row.modifiedAt,
});
```

- Use safe explicit validation messages when returning schema issues. Never include sensitive rejected values in public messages.
- Handlers consume parsed path, body, and query output. Preserve required date, numeric, and null serialization in the mapper.
  See [middleware-pattern.md](middleware-pattern.md) for the validation handoff.
- Keep one schema per validation target. Check repeated/nested query inputs against the actual parser configuration; do not assume a string.
- Defaults, coercions, and transforms are behavior: test that the resulting number, trimmed name, or default reaches application logic.
- Preserve established DTO names and schema layouts. Introduce fields and constraints only when the requested contract needs them.
- Validate cursor structure at the pagination boundary; a base64-looking string alone does not prove a valid cursor.
