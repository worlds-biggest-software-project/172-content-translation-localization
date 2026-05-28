# Content Translation & Localization — Phased Development Plan

> Project: 172-content-translation-localization · Created: 2026-05-25
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | TypeScript (Node.js) | TMS platforms are API-heavy with JSON-native data flows; TypeScript provides type safety for the complex XLIFF/TMX/TBX data structures, first-class JSON handling, and aligns with the target audience (developers using i18n libraries like i18next, react-intl). The frontend shares types with the backend. |
| API framework | Fastify with @fastify/swagger | Highest-performance Node.js framework; built-in OpenAPI 3.1 schema generation from route definitions; plugin architecture suits the modular phase plan; JSON schema validation on request/response bodies. |
| Database | PostgreSQL 16 | Required by XLIFF/TBX/TMX standards alignment: JSONB for flexible metadata, GIN indexes for glossary term search, full-text search for TM fuzzy matching, UUID primary keys, row-level security for multi-tenancy. Data model suggestion 3 (Hybrid Relational + JSONB) is the best fit — compact table count (17) with JSONB flexibility for org-specific workflows. |
| ORM / query builder | Drizzle ORM | Type-safe SQL with zero runtime overhead; supports PostgreSQL JSONB operators natively; generates migration files; avoids the query-hiding of heavier ORMs while providing full TypeScript inference on query results. |
| Migration tool | Drizzle Kit | Integrated with Drizzle ORM; generates SQL migration files from schema changes; supports both push (dev) and migrate (prod) workflows. |
| Task queue | BullMQ (Redis-backed) | Async workloads are central: MT API calls, file import/export, TM indexing, QA check runs, webhook delivery, VCS sync. BullMQ provides delayed jobs, retries, rate limiting, and concurrency control — all needed for MT engine API rate limits. |
| Cache | Redis 7 | Shared with BullMQ; caches TM lookup results, glossary term indexes, and MT engine routing decisions. |
| Frontend | Next.js 15 (App Router) | Server components for translation editor performance; React Server Actions for form mutations; shares TypeScript types with the API; supports SSR for SEO on public-facing pages (docs, pricing). |
| UI components | shadcn/ui + Tailwind CSS | Accessible, composable components; the translation editor needs custom UI (segment panels, side-by-side source/target, inline QA markers) — shadcn provides primitives without locking into a design system. |
| Real-time collaboration | Socket.IO | Multi-user translation editing requires live updates (cursor position, segment locks, comment threads). Socket.IO provides rooms per project/language for scoped broadcasts. |
| Authentication | NextAuth.js v5 | Supports email/password, Google, GitHub, and SAML 2.0 SSO (enterprise requirement from standards.md); session management with JWT or database sessions. |
| MT engine integration | Provider SDK pattern | Abstraction layer with adapters for DeepL, OpenAI, Google Translate, Anthropic — each adapter implements a common `TranslationEngine` interface. New engines added without core changes. |
| File format parsing | Custom parsers + messageformat2 | XLIFF 2.2 (xml2js + custom walker), JSON i18next, PO/POT (gettext-parser), Android XML, iOS .strings, YAML, ARB. Unicode MessageFormat 2 via @messageformat/core for plural/gender handling. |
| Search | PostgreSQL full-text search + pg_trgm | Trigram similarity for fuzzy TM matching (edit-distance based); full-text search for segment/key search. Avoids adding Elasticsearch for MVP — can migrate later. |
| Testing | Vitest + Playwright | Vitest for unit/integration (fast, TypeScript-native, compatible with Node.js). Playwright for E2E browser tests of the translation editor and workflow UI. |
| Code quality | ESLint + Prettier + tsc --noEmit | Standard TypeScript toolchain; strict mode enabled; no-any rule enforced. |
| Package manager | pnpm | Workspace support for monorepo (API, frontend, shared types); faster install than npm; strict dependency resolution. |
| Containerisation | Docker + docker-compose | Self-hosted deployment target; compose orchestrates API, frontend, PostgreSQL, Redis in one command. |
| CI/CD | GitHub Actions | Lint, type-check, test, build, and Docker image push on every PR. |
| Secret management | Environment variables + dotenv | MVP simplicity; API keys for MT engines stored as env vars; production deployments use platform-native secrets (Docker secrets, Kubernetes secrets, AWS SSM). |

### Project Structure

```
content-translation-localization/
├── package.json                    # pnpm workspace root
├── pnpm-workspace.yaml
├── docker-compose.yml
├── Dockerfile.api
├── Dockerfile.web
├── .env.example
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── release.yml
├── packages/
│   └── shared/                     # Shared TypeScript types and utilities
│       ├── package.json
│       ├── tsconfig.json
│       └── src/
│           ├── types/
│           │   ├── organization.ts
│           │   ├── project.ts
│           │   ├── translation.ts
│           │   ├── glossary.ts
│           │   ├── tm.ts
│           │   ├── workflow.ts
│           │   ├── mt-engine.ts
│           │   └── api.ts          # Request/response types
│           ├── constants/
│           │   ├── states.ts       # Translation state machine
│           │   ├── file-formats.ts
│           │   └── bcp47.ts        # BCP 47 tag validation
│           └── utils/
│               ├── hash.ts         # Source text hashing for TM
│               ├── word-count.ts
│               └── bcp47-parse.ts
├── apps/
│   ├── api/                        # Fastify API server
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── src/
│   │       ├── index.ts            # Server bootstrap
│   │       ├── config.ts           # Environment config with Zod validation
│   │       ├── db/
│   │       │   ├── schema.ts       # Drizzle schema definitions
│   │       │   ├── migrate.ts
│   │       │   └── migrations/
│   │       ├── routes/
│   │       │   ├── auth.ts
│   │       │   ├── organizations.ts
│   │       │   ├── projects.ts
│   │       │   ├── components.ts
│   │       │   ├── translations.ts
│   │       │   ├── glossaries.ts
│   │       │   ├── tm.ts
│   │       │   ├── workflows.ts
│   │       │   ├── imports.ts
│   │       │   ├── exports.ts
│   │       │   ├── integrations.ts
│   │       │   ├── qa.ts
│   │       │   └── webhooks.ts
│   │       ├── services/
│   │       │   ├── translation.service.ts
│   │       │   ├── tm.service.ts
│   │       │   ├── glossary.service.ts
│   │       │   ├── qa.service.ts
│   │       │   ├── workflow.service.ts
│   │       │   ├── mt/
│   │       │   │   ├── engine.interface.ts
│   │       │   │   ├── router.ts       # Multi-engine routing
│   │       │   │   ├── deepl.adapter.ts
│   │       │   │   ├── openai.adapter.ts
│   │       │   │   ├── google.adapter.ts
│   │       │   │   └── anthropic.adapter.ts
│   │       │   ├── file-parsers/
│   │       │   │   ├── parser.interface.ts
│   │       │   │   ├── xliff.parser.ts
│   │       │   │   ├── json-i18next.parser.ts
│   │       │   │   ├── po.parser.ts
│   │       │   │   ├── android-xml.parser.ts
│   │       │   │   ├── ios-strings.parser.ts
│   │       │   │   ├── yaml.parser.ts
│   │       │   │   └── arb.parser.ts
│   │       │   └── integrations/
│   │       │       ├── github.service.ts
│   │       │       ├── gitlab.service.ts
│   │       │       └── figma.service.ts
│   │       ├── workers/
│   │       │   ├── mt-translate.worker.ts
│   │       │   ├── file-import.worker.ts
│   │       │   ├── file-export.worker.ts
│   │       │   ├── qa-check.worker.ts
│   │       │   ├── tm-index.worker.ts
│   │       │   └── webhook-delivery.worker.ts
│   │       ├── middleware/
│   │       │   ├── auth.ts
│   │       │   ├── org-context.ts
│   │       │   ├── rate-limit.ts
│   │       │   └── audit.ts
│   │       └── plugins/
│   │           ├── db.ts           # Drizzle connection plugin
│   │           ├── redis.ts
│   │           ├── bullmq.ts
│   │           └── socketio.ts
│   └── web/                        # Next.js frontend
│       ├── package.json
│       ├── tsconfig.json
│       ├── next.config.ts
│       └── src/
│           ├── app/
│           │   ├── layout.tsx
│           │   ├── page.tsx
│           │   ├── (auth)/
│           │   │   ├── login/
│           │   │   └── register/
│           │   └── (dashboard)/
│           │       ├── layout.tsx
│           │       ├── projects/
│           │       ├── translations/
│           │       ├── glossaries/
│           │       ├── tm/
│           │       ├── workflows/
│           │       ├── integrations/
│           │       └── settings/
│           ├── components/
│           │   ├── translation-editor/
│           │   ├── glossary-viewer/
│           │   ├── progress-dashboard/
│           │   ├── workflow-builder/
│           │   └── ui/             # shadcn components
│           ├── hooks/
│           ├── lib/
│           │   ├── api-client.ts
│           │   └── socket.ts
│           └── styles/
├── tests/
│   ├── fixtures/
│   │   ├── xliff/                  # Sample XLIFF 2.2 files
│   │   ├── json-i18next/          # Sample i18next JSON files
│   │   ├── po/                    # Sample PO/POT files
│   │   ├── android/               # Sample Android strings.xml
│   │   └── glossary/              # Sample TBX files
│   ├── unit/
│   ├── integration/
│   └── e2e/
└── docs/
    ├── api.md
    └── self-hosting.md
```

---

## Phase 1: Foundation & Project Scaffolding

### Purpose
Establish the monorepo structure, database schema, configuration management, and development toolchain. After this phase, developers can run `pnpm dev` and have a working API server connected to PostgreSQL and Redis with health checks responding.

### Tasks

#### 1.1 — Monorepo Setup and Toolchain

**What**: Initialize the pnpm workspace with three packages (shared, api, web) and configure all dev tooling.

**Design**:

Root `pnpm-workspace.yaml`:
```yaml
packages:
  - 'packages/*'
  - 'apps/*'
```

Root `package.json` scripts:
```json
{
  "scripts": {
    "dev": "pnpm --filter @ctl/api dev & pnpm --filter @ctl/web dev",
    "build": "pnpm -r build",
    "lint": "pnpm -r lint",
    "typecheck": "pnpm -r typecheck",
    "test": "pnpm -r test",
    "test:e2e": "pnpm --filter @ctl/e2e test",
    "db:generate": "pnpm --filter @ctl/api db:generate",
    "db:migrate": "pnpm --filter @ctl/api db:migrate"
  }
}
```

TypeScript base config (`tsconfig.base.json`):
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "dist",
    "paths": {
      "@ctl/shared": ["../../packages/shared/src"],
      "@ctl/shared/*": ["../../packages/shared/src/*"]
    }
  }
}
```

ESLint config (flat config, `eslint.config.mjs`):
```typescript
import tseslint from 'typescript-eslint';

export default tseslint.config(
  ...tseslint.configs.strictTypeChecked,
  {
    rules: {
      '@typescript-eslint/no-explicit-any': 'error',
      '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
      '@typescript-eslint/consistent-type-imports': 'error',
    },
  },
);
```

**Testing**:
- `Unit: pnpm install completes without peer dependency warnings`
- `Unit: pnpm lint passes on empty project with no errors`
- `Unit: pnpm typecheck passes across all three packages`
- `Unit: pnpm build produces dist/ output for shared, api packages`
- `Unit: @ctl/api can import types from @ctl/shared without errors`

#### 1.2 — Configuration Management

**What**: Define all configuration via environment variables with Zod validation, with sensible defaults for local development.

**Design**:

```typescript
// apps/api/src/config.ts
import { z } from 'zod';

const configSchema = z.object({
  NODE_ENV: z.enum(['development', 'production', 'test']).default('development'),
  PORT: z.coerce.number().default(3001),
  HOST: z.string().default('0.0.0.0'),

  // Database
  DATABASE_URL: z.string().url().default('postgresql://ctl:ctl@localhost:5432/ctl'),
  DATABASE_POOL_SIZE: z.coerce.number().default(10),

  // Redis
  REDIS_URL: z.string().default('redis://localhost:6379'),

  // Auth
  AUTH_SECRET: z.string().min(32),
  AUTH_URL: z.string().url().default('http://localhost:3000'),

  // MT Engines (optional — features degrade gracefully if absent)
  DEEPL_API_KEY: z.string().optional(),
  OPENAI_API_KEY: z.string().optional(),
  GOOGLE_TRANSLATE_API_KEY: z.string().optional(),
  ANTHROPIC_API_KEY: z.string().optional(),

  // Logging
  LOG_LEVEL: z.enum(['trace', 'debug', 'info', 'warn', 'error', 'fatal']).default('info'),
});

export type Config = z.infer<typeof configSchema>;

export function loadConfig(): Config {
  const result = configSchema.safeParse(process.env);
  if (!result.success) {
    console.error('Invalid configuration:', result.error.format());
    process.exit(1);
  }
  return result.data;
}
```

`.env.example`:
```env
NODE_ENV=development
PORT=3001
DATABASE_URL=postgresql://ctl:ctl@localhost:5432/ctl
REDIS_URL=redis://localhost:6379
AUTH_SECRET=change-me-to-at-least-32-characters-long
DEEPL_API_KEY=
OPENAI_API_KEY=
LOG_LEVEL=debug
```

**Testing**:
- `Unit: loadConfig() with all env vars set returns typed Config object`
- `Unit: loadConfig() with missing AUTH_SECRET exits with error message containing field name`
- `Unit: loadConfig() with PORT="not-a-number" exits with coercion error`
- `Unit: loadConfig() with missing optional DEEPL_API_KEY returns Config with undefined deepl key`
- `Unit: loadConfig() with NODE_ENV="invalid" exits with enum error`

#### 1.3 — Database Schema and Migrations

**What**: Implement the Hybrid Relational + JSONB data model (data-model-suggestion-3) using Drizzle ORM schema definitions.

**Design**:

The schema follows data-model-suggestion-3 with 17 tables. Core schema definition:

```typescript
// apps/api/src/db/schema.ts
import { pgTable, uuid, varchar, text, boolean, integer, real,
         timestamp, jsonb, uniqueIndex, index } from 'drizzle-orm/pg-core';

export const organization = pgTable('organization', {
  id: uuid('id').primaryKey().defaultRandom(),
  name: varchar('name', { length: 255 }).notNull(),
  slug: varchar('slug', { length: 100 }).notNull().unique(),
  planTier: varchar('plan_tier', { length: 50 }).notNull().default('free'),
  settings: jsonb('settings').notNull().default({}),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
});

export const appUser = pgTable('app_user', {
  id: uuid('id').primaryKey().defaultRandom(),
  email: varchar('email', { length: 320 }).notNull().unique(),
  displayName: varchar('display_name', { length: 255 }),
  avatarUrl: text('avatar_url'),
  authProvider: varchar('auth_provider', { length: 50 }).notNull().default('email'),
  profile: jsonb('profile').notNull().default({}),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
});

export const orgMember = pgTable('org_member', {
  id: uuid('id').primaryKey().defaultRandom(),
  organizationId: uuid('organization_id').notNull().references(() => organization.id, { onDelete: 'cascade' }),
  userId: uuid('user_id').notNull().references(() => appUser.id, { onDelete: 'cascade' }),
  role: varchar('role', { length: 50 }).notNull().default('translator'),
  permissions: jsonb('permissions').notNull().default([]),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => ({
  orgUserUnique: uniqueIndex('idx_org_member_unique').on(table.organizationId, table.userId),
  orgIdx: index('idx_org_member_org').on(table.organizationId),
  userIdx: index('idx_org_member_user').on(table.userId),
}));

export const language = pgTable('language', {
  id: uuid('id').primaryKey().defaultRandom(),
  bcp47Tag: varchar('bcp47_tag', { length: 35 }).notNull().unique(),
  englishName: varchar('english_name', { length: 255 }).notNull(),
  nativeName: varchar('native_name', { length: 255 }),
  direction: varchar('direction', { length: 3 }).notNull().default('ltr'),
  localeData: jsonb('locale_data').notNull().default({}),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
});

export const project = pgTable('project', {
  id: uuid('id').primaryKey().defaultRandom(),
  organizationId: uuid('organization_id').notNull().references(() => organization.id, { onDelete: 'cascade' }),
  name: varchar('name', { length: 255 }).notNull(),
  slug: varchar('slug', { length: 100 }).notNull(),
  description: text('description'),
  sourceLanguageId: uuid('source_language_id').notNull().references(() => language.id),
  targetLanguages: uuid('target_languages').array().notNull().default([]),
  settings: jsonb('settings').notNull().default({}),
  isArchived: boolean('is_archived').notNull().default(false),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => ({
  orgSlugUnique: uniqueIndex('idx_project_org_slug').on(table.organizationId, table.slug),
  orgIdx: index('idx_project_org').on(table.organizationId),
}));

export const component = pgTable('component', {
  id: uuid('id').primaryKey().defaultRandom(),
  projectId: uuid('project_id').notNull().references(() => project.id, { onDelete: 'cascade' }),
  name: varchar('name', { length: 255 }).notNull(),
  slug: varchar('slug', { length: 100 }).notNull(),
  fileFormat: varchar('file_format', { length: 50 }).notNull(),
  filePattern: varchar('file_pattern', { length: 500 }),
  metadata: jsonb('metadata').notNull().default({}),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => ({
  projectSlugUnique: uniqueIndex('idx_component_proj_slug').on(table.projectId, table.slug),
  projectIdx: index('idx_component_project').on(table.projectId),
}));

export const translationUnit = pgTable('translation_unit', {
  id: uuid('id').primaryKey().defaultRandom(),
  componentId: uuid('component_id').notNull().references(() => component.id, { onDelete: 'cascade' }),
  key: varchar('key', { length: 1000 }).notNull(),
  sourceText: text('source_text').notNull(),
  sourceHash: varchar('source_hash', { length: 64 }).notNull(),
  wordCount: integer('word_count').notNull().default(0),
  charCount: integer('char_count').notNull().default(0),
  metadata: jsonb('metadata').notNull().default({}),
  isHidden: boolean('is_hidden').notNull().default(false),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => ({
  componentKeyUnique: uniqueIndex('idx_tu_comp_key').on(table.componentId, table.key),
  componentIdx: index('idx_tu_component').on(table.componentId),
  sourceHashIdx: index('idx_tu_source_hash').on(table.sourceHash),
}));

export const translation = pgTable('translation', {
  id: uuid('id').primaryKey().defaultRandom(),
  translationUnitId: uuid('translation_unit_id').notNull().references(() => translationUnit.id, { onDelete: 'cascade' }),
  languageId: uuid('language_id').notNull().references(() => language.id),
  targetText: text('target_text'),
  state: varchar('state', { length: 20 }).notNull().default('untranslated'),
  translatorId: uuid('translator_id').references(() => appUser.id),
  reviewerId: uuid('reviewer_id').references(() => appUser.id),
  translatedAt: timestamp('translated_at', { withTimezone: true }),
  reviewedAt: timestamp('reviewed_at', { withTimezone: true }),
  approvedAt: timestamp('approved_at', { withTimezone: true }),
  aiData: jsonb('ai_data').notNull().default({}),
  qaResults: jsonb('qa_results').notNull().default([]),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => ({
  tuLangUnique: uniqueIndex('idx_translation_tu_lang').on(table.translationUnitId, table.languageId),
  tuIdx: index('idx_translation_tu').on(table.translationUnitId),
  langIdx: index('idx_translation_lang').on(table.languageId),
  stateIdx: index('idx_translation_state').on(table.state),
}));

// Additional tables: translationMemory, tmEntry, glossary, glossaryTerm,
// workflowTemplate, workflowTask, comment, integration, auditLog
// follow the same pattern from data-model-suggestion-3
```

Translation state machine (shared package):
```typescript
// packages/shared/src/constants/states.ts
export const TRANSLATION_STATES = [
  'untranslated',
  'machine_translated',
  'translated',
  'reviewed',
  'approved',
  'rejected',
] as const;

export type TranslationState = typeof TRANSLATION_STATES[number];

export const VALID_STATE_TRANSITIONS: Record<TranslationState, TranslationState[]> = {
  untranslated:        ['machine_translated', 'translated'],
  machine_translated:  ['translated', 'reviewed', 'approved'],
  translated:          ['reviewed', 'approved', 'rejected'],
  reviewed:            ['approved', 'rejected', 'translated'],
  approved:            ['translated'],  // re-open if source changes
  rejected:            ['translated', 'machine_translated'],
};

export function isValidTransition(from: TranslationState, to: TranslationState): boolean {
  return VALID_STATE_TRANSITIONS[from]?.includes(to) ?? false;
}
```

**Testing**:
- `Unit: drizzle-kit generate produces migration SQL for all 17 tables`
- `Integration (real DB): migration applies cleanly to empty PostgreSQL database`
- `Integration (real DB): migration is idempotent — running twice does not error`
- `Unit: all unique constraints defined in schema match data-model-suggestion-3`
- `Unit: JSONB default values are valid (empty object or empty array)`
- `Unit: isValidTransition("untranslated", "translated") returns true`
- `Unit: isValidTransition("approved", "rejected") returns false`
- `Unit: isValidTransition("rejected", "translated") returns true`

#### 1.4 — API Server Bootstrap

**What**: Create the Fastify server with health check, database connection, Redis connection, and OpenAPI documentation endpoint.

**Design**:

```typescript
// apps/api/src/index.ts
import Fastify from 'fastify';
import fastifySwagger from '@fastify/swagger';
import fastifySwaggerUi from '@fastify/swagger-ui';
import fastifyCors from '@fastify/cors';
import { loadConfig } from './config.js';
import { dbPlugin } from './plugins/db.js';
import { redisPlugin } from './plugins/redis.js';

const config = loadConfig();

const app = Fastify({
  logger: {
    level: config.LOG_LEVEL,
    transport: config.NODE_ENV === 'development'
      ? { target: 'pino-pretty' }
      : undefined,
  },
});

// Plugins
await app.register(fastifyCors, { origin: config.AUTH_URL });
await app.register(fastifySwagger, {
  openapi: {
    info: {
      title: 'Content Translation & Localization API',
      version: '0.1.0',
      description: 'AI-native translation management platform',
    },
    servers: [{ url: `http://localhost:${config.PORT}` }],
  },
});
await app.register(fastifySwaggerUi, { routePrefix: '/docs' });
await app.register(dbPlugin, { connectionString: config.DATABASE_URL });
await app.register(redisPlugin, { url: config.REDIS_URL });

// Health check
app.get('/health', {
  schema: {
    response: {
      200: {
        type: 'object',
        properties: {
          status: { type: 'string', enum: ['ok'] },
          version: { type: 'string' },
          database: { type: 'string', enum: ['connected', 'disconnected'] },
          redis: { type: 'string', enum: ['connected', 'disconnected'] },
        },
      },
    },
  },
}, async (request, reply) => {
  const dbStatus = await app.db.execute('SELECT 1').then(() => 'connected' as const).catch(() => 'disconnected' as const);
  const redisStatus = app.redis.status === 'ready' ? 'connected' as const : 'disconnected' as const;
  return { status: 'ok', version: '0.1.0', database: dbStatus, redis: redisStatus };
});

await app.listen({ port: config.PORT, host: config.HOST });
```

**Testing**:
- `Integration (real): GET /health returns 200 with status "ok", database "connected", redis "connected"`
- `Integration (real): GET /docs returns Swagger UI HTML`
- `Integration (real): GET /docs/json returns OpenAPI 3.1 spec with health endpoint documented`
- `Unit: server starts on configured PORT`
- `Unit: server logs at configured LOG_LEVEL`

#### 1.5 — Docker Compose Development Environment

**What**: Create Docker Compose configuration for local development with PostgreSQL, Redis, API, and web containers.

**Design**:

```yaml
# docker-compose.yml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: ctl
      POSTGRES_PASSWORD: ctl
      POSTGRES_DB: ctl
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ctl"]
      interval: 5s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 5

  api:
    build:
      context: .
      dockerfile: Dockerfile.api
    ports:
      - "3001:3001"
    environment:
      DATABASE_URL: postgresql://ctl:ctl@postgres:5432/ctl
      REDIS_URL: redis://redis:6379
      AUTH_SECRET: dev-secret-must-be-at-least-32-chars
      NODE_ENV: development
      LOG_LEVEL: debug
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy

  web:
    build:
      context: .
      dockerfile: Dockerfile.web
    ports:
      - "3000:3000"
    environment:
      NEXT_PUBLIC_API_URL: http://localhost:3001
      AUTH_SECRET: dev-secret-must-be-at-least-32-chars
      AUTH_URL: http://localhost:3000
    depends_on:
      - api

volumes:
  pgdata:
```

**Testing**:
- `Integration: docker compose up --build starts all 4 services without errors`
- `Integration: API health check returns database "connected" when using compose PostgreSQL`
- `Integration: docker compose down --volumes cleans up all resources`

#### 1.6 — BCP 47 Language Seed Data

**What**: Create a seed script that populates the `language` table with common BCP 47 locales including CLDR plural rules and directionality data.

**Design**:

```typescript
// apps/api/src/db/seed-languages.ts
import type { InferInsertModel } from 'drizzle-orm';
import type { language } from './schema.js';

type NewLanguage = InferInsertModel<typeof language>;

export const SEED_LANGUAGES: NewLanguage[] = [
  {
    bcp47Tag: 'en-US',
    englishName: 'English (United States)',
    nativeName: 'English (United States)',
    direction: 'ltr',
    localeData: { plural_forms: 2, plural_rule: 'n != 1', script_code: 'Latn',
      number_format: { decimal: '.', grouping: ',' },
      date_format: { short: 'M/d/yyyy', long: 'MMMM d, yyyy' } },
  },
  {
    bcp47Tag: 'de-DE',
    englishName: 'German (Germany)',
    nativeName: 'Deutsch (Deutschland)',
    direction: 'ltr',
    localeData: { plural_forms: 2, plural_rule: 'n != 1', script_code: 'Latn',
      number_format: { decimal: ',', grouping: '.' },
      date_format: { short: 'dd.MM.yyyy', long: 'd. MMMM yyyy' } },
  },
  {
    bcp47Tag: 'ar-SA',
    englishName: 'Arabic (Saudi Arabia)',
    nativeName: 'العربية (المملكة العربية السعودية)',
    direction: 'rtl',
    localeData: { plural_forms: 6, plural_rule: 'Arabic CLDR plural rules', script_code: 'Arab' },
  },
  {
    bcp47Tag: 'zh-Hans-CN',
    englishName: 'Chinese Simplified (China)',
    nativeName: '中文（简体，中国）',
    direction: 'ltr',
    localeData: { plural_forms: 1, plural_rule: '0', script_code: 'Hans' },
  },
  {
    bcp47Tag: 'ja-JP',
    englishName: 'Japanese (Japan)',
    nativeName: '日本語（日本）',
    direction: 'ltr',
    localeData: { plural_forms: 1, plural_rule: '0', script_code: 'Jpan' },
  },
  // ... 50+ additional languages covering all major BCP 47 tags
];
```

**Testing**:
- `Integration (real DB): seed script inserts all languages without duplicate key errors`
- `Integration (real DB): seed script is idempotent — running twice does not create duplicates (upsert)`
- `Unit: every seed language has a valid BCP 47 tag matching RFC 5646 syntax`
- `Unit: every RTL language (ar, he, fa, ur) has direction "rtl"`
- `Unit: every language has at least plural_forms and script_code in localeData`

---

## Phase 2: Authentication & Multi-Tenancy

### Purpose
Implement user authentication, organization management, and role-based access control. After this phase, users can register, log in (email + OAuth), create organizations, invite members, and access is scoped by organization membership and role.

### Tasks

#### 2.1 — Authentication with NextAuth.js

**What**: Implement email/password and OAuth (Google, GitHub) authentication with JWT sessions.

**Design**:

```typescript
// apps/web/src/app/api/auth/[...nextauth]/route.ts
import NextAuth from 'next-auth';
import CredentialsProvider from 'next-auth/providers/credentials';
import GoogleProvider from 'next-auth/providers/google';
import GitHubProvider from 'next-auth/providers/github';

export const { handlers, auth, signIn, signOut } = NextAuth({
  providers: [
    CredentialsProvider({
      name: 'Email',
      credentials: {
        email: { label: 'Email', type: 'email' },
        password: { label: 'Password', type: 'password' },
      },
      async authorize(credentials) {
        // Validate against API: POST /api/v1/auth/verify
        // Returns user object or null
      },
    }),
    GoogleProvider({ clientId: process.env.GOOGLE_CLIENT_ID!, clientSecret: process.env.GOOGLE_CLIENT_SECRET! }),
    GitHubProvider({ clientId: process.env.GITHUB_CLIENT_ID!, clientSecret: process.env.GITHUB_CLIENT_SECRET! }),
  ],
  callbacks: {
    async jwt({ token, user }) {
      if (user) { token.userId = user.id; }
      return token;
    },
    async session({ session, token }) {
      session.user.id = token.userId as string;
      return session;
    },
  },
});
```

API auth verification endpoint:
```typescript
// POST /api/v1/auth/register
interface RegisterRequest {
  email: string;
  password: string;   // min 8 chars, hashed with argon2
  displayName?: string;
}
interface RegisterResponse {
  user: { id: string; email: string; displayName: string | null };
}

// POST /api/v1/auth/verify
interface VerifyRequest {
  email: string;
  password: string;
}
interface VerifyResponse {
  user: { id: string; email: string; displayName: string | null } | null;
}
```

**Testing**:
- `Integration (mocked): register with valid email/password returns 201 with user object`
- `Integration (mocked): register with duplicate email returns 409 Conflict`
- `Integration (mocked): register with password <8 chars returns 400 validation error`
- `Integration (mocked): verify with correct credentials returns user object`
- `Integration (mocked): verify with wrong password returns null`
- `Unit: password is hashed with argon2 — raw password never stored`
- `E2E: complete sign-up flow → redirect to dashboard`

#### 2.2 — Organization CRUD and Membership

**What**: Implement organization creation, listing, member invitation, and role assignment.

**Design**:

```typescript
// API endpoints
// POST   /api/v1/organizations           — create org
// GET    /api/v1/organizations           — list user's orgs
// GET    /api/v1/organizations/:slug     — get org details
// PATCH  /api/v1/organizations/:slug     — update org settings
// DELETE /api/v1/organizations/:slug     — delete org (owner only)

// POST   /api/v1/organizations/:slug/members          — invite member
// GET    /api/v1/organizations/:slug/members           — list members
// PATCH  /api/v1/organizations/:slug/members/:userId   — change role
// DELETE /api/v1/organizations/:slug/members/:userId   — remove member

interface CreateOrganizationRequest {
  name: string;
  slug: string;  // URL-safe, unique, 3-100 chars, lowercase alphanumeric + hyphens
}

interface InviteMemberRequest {
  email: string;
  role: 'admin' | 'manager' | 'translator' | 'reviewer' | 'viewer';
}

type OrgRole = 'owner' | 'admin' | 'manager' | 'translator' | 'reviewer' | 'viewer';

// Role hierarchy (each role includes permissions of roles below it):
// owner > admin > manager > reviewer > translator > viewer
const ROLE_PERMISSIONS: Record<OrgRole, string[]> = {
  viewer:      ['project.read', 'translation.read'],
  translator:  ['project.read', 'translation.read', 'translation.create', 'translation.update'],
  reviewer:    ['project.read', 'translation.read', 'translation.create', 'translation.update', 'translation.review'],
  manager:     ['project.read', 'project.create', 'project.update', 'translation.*', 'glossary.*', 'tm.*', 'workflow.*'],
  admin:       ['*', '-organization.delete'],
  owner:       ['*'],
};
```

**Testing**:
- `Integration: create org with valid slug returns 201`
- `Integration: create org with duplicate slug returns 409`
- `Integration: list orgs returns only orgs user belongs to`
- `Integration: invite member sends invitation (mocked email)`
- `Integration: non-owner cannot delete organization — returns 403`
- `Integration: viewer cannot create translations — returns 403`
- `Unit: ROLE_PERMISSIONS hierarchy — admin includes all manager permissions`

#### 2.3 — API Authentication Middleware

**What**: Create Fastify middleware that validates JWT tokens, resolves the current user, and injects organization context.

**Design**:

```typescript
// apps/api/src/middleware/auth.ts
import type { FastifyRequest, FastifyReply } from 'fastify';
import { verifyJWT } from '../lib/jwt.js';

declare module 'fastify' {
  interface FastifyRequest {
    userId: string;
    orgId: string | null;
    orgRole: OrgRole | null;
  }
}

export async function authMiddleware(request: FastifyRequest, reply: FastifyReply): Promise<void> {
  const token = request.headers.authorization?.replace('Bearer ', '');
  if (!token) {
    return reply.status(401).send({ error: 'Authentication required' });
  }
  const payload = await verifyJWT(token);
  if (!payload) {
    return reply.status(401).send({ error: 'Invalid or expired token' });
  }
  request.userId = payload.userId;
}

// apps/api/src/middleware/org-context.ts
export async function orgContextMiddleware(request: FastifyRequest, reply: FastifyReply): Promise<void> {
  const orgSlug = (request.params as { orgSlug?: string }).orgSlug;
  if (!orgSlug) return;

  const membership = await findMembership(request.userId, orgSlug);
  if (!membership) {
    return reply.status(403).send({ error: 'Not a member of this organization' });
  }
  request.orgId = membership.organizationId;
  request.orgRole = membership.role;
}
```

**Testing**:
- `Unit: request without Authorization header returns 401`
- `Unit: request with expired JWT returns 401`
- `Unit: request with valid JWT sets request.userId`
- `Integration: request to org-scoped endpoint by non-member returns 403`
- `Integration: request to org-scoped endpoint by member sets orgId and orgRole`

---

## Phase 3: Project & Translation Core

### Purpose
Implement the core translation management workflow: projects, components, translation units, and translations with state management. After this phase, users can create projects, import source strings, view translation progress, and manually create/edit translations.

### Tasks

#### 3.1 — Project and Component CRUD

**What**: Implement project creation, target language configuration, and component management endpoints.

**Design**:

```typescript
// API Routes
// POST   /api/v1/orgs/:orgSlug/projects              — create project
// GET    /api/v1/orgs/:orgSlug/projects              — list projects
// GET    /api/v1/orgs/:orgSlug/projects/:projectSlug — get project with progress stats
// PATCH  /api/v1/orgs/:orgSlug/projects/:projectSlug — update project
// DELETE /api/v1/orgs/:orgSlug/projects/:projectSlug — archive project

// POST   /api/v1/orgs/:orgSlug/projects/:projectSlug/components     — add component
// GET    /api/v1/orgs/:orgSlug/projects/:projectSlug/components     — list components
// PATCH  /api/v1/orgs/:orgSlug/projects/:projectSlug/components/:id — update component
// DELETE /api/v1/orgs/:orgSlug/projects/:projectSlug/components/:id — remove component

interface CreateProjectRequest {
  name: string;
  slug: string;
  description?: string;
  sourceLanguageTag: string;     // BCP 47 tag, e.g. "en-US"
  targetLanguageTags: string[];  // BCP 47 tags
  settings?: ProjectSettings;
}

interface ProjectSettings {
  workflowTemplateId?: string;
  mtEngines?: string[];           // engine names in priority order
  glossaryIds?: string[];
  tmIds?: string[];
  qaRules?: {
    placeholderCheck: boolean;
    lengthCheck: { enabled: boolean; maxExpansion: number };
    glossaryEnforcement: 'strict' | 'warning' | 'off';
    mlQualityThreshold: number;   // 0.0-1.0
  };
  autoApprove?: {
    enabled: boolean;
    minConfidence: number;
    excludedRiskLevels: string[];
  };
}

interface ProjectWithProgress {
  id: string;
  name: string;
  slug: string;
  sourceLanguage: LanguageSummary;
  targetLanguages: LanguageSummary[];
  progress: {
    totalUnits: number;
    totalWords: number;
    byLanguage: Record<string, {
      translated: number;
      reviewed: number;
      approved: number;
      progressPct: number;
    }>;
  };
}
```

**Testing**:
- `Integration: create project with valid data returns 201 with project object`
- `Integration: create project with invalid BCP 47 source language returns 400`
- `Integration: get project includes progress stats aggregated per target language`
- `Integration: archive project sets is_archived=true but does not delete data`
- `Integration: list projects excludes archived projects by default`
- `Integration: add component to project returns 201`
- `Unit: project slug validation rejects uppercase, spaces, special characters`

#### 3.2 — Translation Unit and Translation CRUD

**What**: Implement creation, retrieval, and editing of translation units and their translations per language.

**Design**:

```typescript
// API Routes
// POST   /api/v1/orgs/:orgSlug/projects/:projectSlug/units          — create translation unit
// GET    /api/v1/orgs/:orgSlug/projects/:projectSlug/units          — list units (paginated, filterable)
// GET    /api/v1/orgs/:orgSlug/projects/:projectSlug/units/:id      — get unit with all translations
// PATCH  /api/v1/orgs/:orgSlug/projects/:projectSlug/units/:id      — update source text/metadata

// GET    /api/v1/orgs/:orgSlug/projects/:projectSlug/translations   — list translations (filterable by language, state)
// PUT    /api/v1/orgs/:orgSlug/projects/:projectSlug/translations/:id — update translation text + state transition

interface CreateTranslationUnitRequest {
  key: string;
  sourceText: string;
  componentId: string;
  metadata?: {
    context?: string;
    maxLength?: number;
    placeholders?: Array<{ name: string; format: string }>;
    screenshotUrl?: string;
    tags?: string[];
    priority?: 'low' | 'normal' | 'high' | 'critical';
  };
}

interface UpdateTranslationRequest {
  targetText: string;
  state: TranslationState;   // must be a valid transition from current state
}

// Pagination and filtering
interface ListUnitsQuery {
  page?: number;              // default 1
  perPage?: number;           // default 50, max 200
  componentId?: string;
  search?: string;            // full-text search on key + source_text
  state?: TranslationState;   // filter by translation state for a specific language
  languageTag?: string;       // which language's state to filter by
  hasQaIssues?: boolean;
  sortBy?: 'key' | 'created_at' | 'updated_at' | 'word_count';
  sortOrder?: 'asc' | 'desc';
}
```

Source text hashing utility:
```typescript
// packages/shared/src/utils/hash.ts
import { createHash } from 'crypto';

export function computeSourceHash(text: string): string {
  const normalized = text.trim().replace(/\s+/g, ' ').toLowerCase();
  return createHash('sha256').update(normalized, 'utf8').digest('hex');
}
```

**Testing**:
- `Integration: create translation unit computes source_hash and word_count automatically`
- `Integration: create unit with duplicate key in same component returns 409`
- `Integration: update translation with valid state transition succeeds`
- `Integration: update translation with invalid state transition returns 400 with explanation`
- `Integration: list units with search="welcome" returns units where key or source_text contains "welcome"`
- `Integration: list units with state=untranslated&languageTag=de-DE returns only untranslated German segments`
- `Unit: computeSourceHash normalizes whitespace — "hello  world" and "hello world" produce same hash`
- `Unit: computeSourceHash is case-insensitive — "Hello" and "hello" produce same hash`
- `Unit: word count for "Hello, world!" is 2`

#### 3.3 — Translation Progress Computation

**What**: Implement real-time progress calculation per project, component, and language, stored in a materialized progress cache.

**Design**:

```typescript
// apps/api/src/services/progress.service.ts

interface ProgressStats {
  totalUnits: number;
  totalWords: number;
  untranslated: number;
  machineTranslated: number;
  translated: number;
  reviewed: number;
  approved: number;
  rejected: number;
  progressPct: number;  // (translated + reviewed + approved) / total * 100
}

async function computeProgress(
  projectId: string,
  componentId?: string,
  languageId?: string,
): Promise<ProgressStats> {
  // SQL: count translations grouped by state
  // JOIN translation_unit -> component -> project for scoping
  // Cache result in Redis with key: progress:{projectId}:{componentId}:{languageId}
  // TTL: 30 seconds (invalidated on translation state change)
}

// Progress cache invalidation: called from translation update handlers
async function invalidateProgressCache(projectId: string, componentId: string, languageId: string): Promise<void> {
  const patterns = [
    `progress:${projectId}:*`,
  ];
  // Delete all matching keys
}
```

**Testing**:
- `Integration: project with 100 units, 50 translated in de-DE returns progressPct 50.0`
- `Integration: progress computation counts words, not just units`
- `Integration: approving a translation increases approved count and progressPct`
- `Integration: progress is cached in Redis — second call hits cache (no DB query)`
- `Integration: translation state change invalidates progress cache`
- `Unit: progressPct calculation handles zero total units without division by zero`

#### 3.4 — Audit Logging

**What**: Implement append-only audit log that records every data mutation with before/after values.

**Design**:

```typescript
// apps/api/src/middleware/audit.ts
interface AuditEntry {
  organizationId: string;
  actorId: string;
  action: string;            // e.g. "translation.updated", "project.created"
  resourceType: string;      // e.g. "translation", "project"
  resourceId: string;
  changes?: Record<string, { old: unknown; new: unknown }>;
  context?: {
    ip: string;
    userAgent: string;
    correlationId: string;
  };
}

// Fastify hook: capture IP and user agent from request
// Service layer: log mutations via auditService.log(entry)
// Database: INSERT only — no UPDATE or DELETE on audit_log table
```

**Testing**:
- `Integration: creating a translation inserts audit_log entry with action "translation.created"`
- `Integration: updating translation text inserts entry with changes showing old and new target_text`
- `Integration: audit log entries cannot be updated or deleted via API`
- `Integration: GET /api/v1/orgs/:slug/audit-log returns paginated entries filtered by resource_type`
- `Unit: audit entries include correlation_id from request headers for tracing`

---

## Phase 4: File Import/Export

### Purpose
Implement file format parsers for the most common localization formats, enabling bulk import of source strings and export of translated content. After this phase, users can upload XLIFF, JSON (i18next), PO/POT, and Android XML files and download translated files in the same formats.

### Tasks

#### 4.1 — File Parser Interface and Registry

**What**: Define the common parser interface and a registry that maps file formats to their parser implementations.

**Design**:

```typescript
// apps/api/src/services/file-parsers/parser.interface.ts

export interface ParsedUnit {
  key: string;
  sourceText: string;
  targetText?: string;
  context?: string;
  maxLength?: number;
  placeholders?: Array<{ name: string; format: string }>;
  metadata?: Record<string, unknown>;
}

export interface ParseResult {
  units: ParsedUnit[];
  sourceLanguage?: string;   // BCP 47 tag if detectable from file
  targetLanguage?: string;
  metadata: {
    format: string;
    version?: string;
    tool?: string;
  };
  warnings: string[];
}

export interface FileParser {
  readonly format: string;
  readonly extensions: string[];
  readonly mimeTypes: string[];
  parse(content: Buffer, options?: ParseOptions): Promise<ParseResult>;
  serialize(units: ParsedUnit[], options?: SerializeOptions): Promise<Buffer>;
}

export interface ParseOptions {
  sourceLanguage?: string;
  targetLanguage?: string;
}

export interface SerializeOptions {
  sourceLanguage: string;
  targetLanguage: string;
  includeUntranslated?: boolean;
}

// Registry
const PARSERS: Map<string, FileParser> = new Map();
export function registerParser(parser: FileParser): void {
  PARSERS.set(parser.format, parser);
  for (const ext of parser.extensions) {
    PARSERS.set(ext, parser);
  }
}
export function getParser(formatOrExtension: string): FileParser | undefined {
  return PARSERS.get(formatOrExtension);
}
```

**Testing**:
- `Unit: registerParser adds parser to registry by format and all extensions`
- `Unit: getParser("xliff") returns XLIFF parser`
- `Unit: getParser(".json") returns JSON i18next parser`
- `Unit: getParser("unknown") returns undefined`

#### 4.2 — XLIFF 2.2 Parser

**What**: Implement XLIFF 2.2 parser conforming to ISO 21720 / OASIS XLIFF 2.2 specification.

**Design**:

```typescript
// apps/api/src/services/file-parsers/xliff.parser.ts
// Parses XLIFF 2.2 XML documents following the OASIS specification.
// Maps <xliff><file><unit><segment> hierarchy to ParsedUnit[].
// Handles:
//   - <source> and <target> elements within <segment>
//   - <notes> elements for context
//   - Inline codes: <ph>, <sc>, <ec>, <mrk> preserved as placeholder metadata
//   - srcLang and trgLang attributes on <xliff> element
//   - translate="no" attribute to skip non-translatable units

export class XliffParser implements FileParser {
  readonly format = 'xliff';
  readonly extensions = ['.xlf', '.xliff'];
  readonly mimeTypes = ['application/xliff+xml'];

  async parse(content: Buffer, options?: ParseOptions): Promise<ParseResult>;
  async serialize(units: ParsedUnit[], options?: SerializeOptions): Promise<Buffer>;
}
```

**Testing**:
- `Fixture: parse valid XLIFF 2.2 file with 10 units returns 10 ParsedUnits`
- `Fixture: parse XLIFF with inline <ph> elements preserves placeholder metadata`
- `Fixture: parse XLIFF with translate="no" unit excludes it from results`
- `Fixture: parse XLIFF extracts srcLang and trgLang as BCP 47 tags`
- `Fixture: serialize 5 units to XLIFF 2.2 produces valid XML with correct namespace`
- `Unit: parse XLIFF 1.2 file returns warning about version mismatch`
- `Unit: parse malformed XML returns error with line number`

#### 4.3 — JSON i18next and PO/POT Parsers

**What**: Implement parsers for JSON i18next format (nested and flat) and GNU gettext PO/POT format.

**Design**:

JSON i18next parser handles:
- Flat keys: `{ "welcome": "Welcome" }`
- Nested keys: `{ "auth": { "login": "Log in" } }` → key = `auth.login`
- Plurals: `{ "items_one": "1 item", "items_other": "{{count}} items" }` → linked plural forms
- Interpolation: `{{name}}` → placeholder metadata

PO/POT parser uses `gettext-parser` library:
- `.pot` files contain source strings only (msgid)
- `.po` files contain source + translation (msgid + msgstr)
- Handles plural forms (msgid_plural, msgstr[0], msgstr[1], etc.)
- Preserves translator comments (#.) and extracted comments (#:)

```typescript
export class JsonI18nextParser implements FileParser {
  readonly format = 'json_i18next';
  readonly extensions = ['.json'];
  readonly mimeTypes = ['application/json'];
}

export class PoParser implements FileParser {
  readonly format = 'po';
  readonly extensions = ['.po', '.pot'];
  readonly mimeTypes = ['text/x-gettext-translation'];
}
```

**Testing**:
- `Fixture: parse flat JSON with 20 keys returns 20 ParsedUnits`
- `Fixture: parse nested JSON flattens keys with dot separator`
- `Fixture: parse JSON with i18next plurals groups _one/_other variants`
- `Fixture: parse JSON with {{name}} interpolation detects placeholder`
- `Fixture: serialize units to flat JSON with sorted keys`
- `Fixture: parse .pot file extracts msgid as sourceText, no targetText`
- `Fixture: parse .po file extracts msgid as sourceText, msgstr as targetText`
- `Fixture: parse .po with plural forms creates linked translation entries`
- `Fixture: serialize to .po preserves translator comments`

#### 4.4 — Android XML and iOS Strings Parsers

**What**: Implement parsers for Android `strings.xml` and iOS `.strings` / `.stringsdict` formats.

**Design**:

Android XML parser:
- `<string name="key">value</string>` → simple string
- `<plurals name="key">` → plural forms
- `<string-array name="key">` → array of strings (each gets indexed key)
- Handles XML entities and CDATA sections

iOS Strings parser:
- `"key" = "value";` format
- Handles escape sequences (`\n`, `\"`, `\\`)
- `.stringsdict` plist XML for plural forms

**Testing**:
- `Fixture: parse Android strings.xml with 15 strings returns 15 ParsedUnits`
- `Fixture: parse Android plurals element creates linked plural entries`
- `Fixture: parse Android string with %1$s placeholder detects positional format`
- `Fixture: parse iOS .strings file with 10 entries returns 10 ParsedUnits`
- `Fixture: parse iOS .stringsdict with plural rules extracts all plural forms`
- `Fixture: serialize to Android XML escapes special characters correctly`

#### 4.5 — File Import Pipeline

**What**: Implement the async file import workflow: upload file, enqueue parsing job, create/update translation units, and report stats.

**Design**:

```typescript
// API endpoint
// POST /api/v1/orgs/:orgSlug/projects/:projectSlug/imports
// Content-Type: multipart/form-data
// Fields: file (binary), componentId (string), languageTag? (string)
// Returns: { importId: string, status: "queued" }

// GET /api/v1/orgs/:orgSlug/projects/:projectSlug/imports/:importId
// Returns: { importId, status, stats: { added, updated, deleted, unchanged, errors }, errors: [...] }

// Worker: mt-translate.worker.ts (reused pattern)
// 1. Detect file format from extension / content
// 2. Parse with appropriate parser
// 3. For each ParsedUnit:
//    a. Compute source_hash
//    b. Upsert translation_unit (insert or update if source changed)
//    c. If targetText present and languageTag specified, create/update translation
// 4. Detect deleted keys (present in DB but not in file) — mark as hidden, don't delete
// 5. Update import record with stats

interface ImportStats {
  added: number;
  updated: number;
  unchanged: number;
  hidden: number;    // keys in DB but not in file
  errors: number;
}
```

**Testing**:
- `Integration: upload JSON i18next file creates translation units with correct keys and source_hash`
- `Integration: re-import same file results in stats { added: 0, updated: 0, unchanged: N }`
- `Integration: import file with changed source text updates source_text and source_hash`
- `Integration: import file missing a previously imported key marks it as hidden`
- `Integration: import with target language creates translations in that language`
- `Integration: import invalid file returns error with parser message`
- `Integration: GET import status returns progress while parsing is in progress`
- `Unit: large file (10000+ keys) does not timeout — uses streaming/batched inserts`

#### 4.6 — File Export Pipeline

**What**: Implement file export in all supported formats, downloading translated content for a specific language.

**Design**:

```typescript
// GET /api/v1/orgs/:orgSlug/projects/:projectSlug/exports
// Query params: componentId, languageTag, format, includeUntranslated (bool), minState (translation state threshold)
// Returns: file download (Content-Disposition: attachment)

// The export:
// 1. Query all translation_units for the component
// 2. Join with translations for the requested language
// 3. Filter by minState (default: "translated" — excludes untranslated and machine_translated)
// 4. Serialize using the appropriate parser's serialize() method
// 5. Return as downloadable file with correct MIME type and extension
```

**Testing**:
- `Integration: export JSON i18next for de-DE returns only translated/approved German strings`
- `Integration: export with includeUntranslated=true includes source text as fallback`
- `Integration: export PO file for fr-FR produces valid .po with msgstr populated`
- `Integration: export XLIFF 2.2 for ja-JP produces valid XML with trgLang="ja-JP"`
- `Integration: export Android XML preserves plural structures`
- `Integration: export with minState="approved" excludes reviewed-but-not-approved translations`

---

## Phase 5: Translation Memory

### Purpose
Implement Translation Memory (TM) storage, lookup, and auto-suggestion aligned with TMX 1.4b. After this phase, translators see TM match suggestions when editing, approved translations auto-populate the TM, and TM can be shared across projects.

### Tasks

#### 5.1 — Translation Memory CRUD and Project Association

**What**: Implement TM creation, management, and project linking with priority ordering.

**Design**:

```typescript
// API Routes
// POST   /api/v1/orgs/:orgSlug/tms               — create TM
// GET    /api/v1/orgs/:orgSlug/tms               — list TMs
// DELETE /api/v1/orgs/:orgSlug/tms/:id            — delete TM
// POST   /api/v1/orgs/:orgSlug/tms/:id/import     — import TMX file
// GET    /api/v1/orgs/:orgSlug/tms/:id/export     — export as TMX

// Link TM to project:
// POST   /api/v1/orgs/:orgSlug/projects/:slug/tms  — { tmId, priority, isWritable }
// DELETE /api/v1/orgs/:orgSlug/projects/:slug/tms/:tmId

interface CreateTMRequest {
  name: string;
  description?: string;
  sourceLanguageTag: string;
}
```

**Testing**:
- `Integration: create TM and link to project with priority 1`
- `Integration: link same TM to multiple projects succeeds`
- `Integration: import TMX file populates tm_entry table`
- `Integration: export TM produces valid TMX 1.4b XML`
- `Unit: TMX import handles TMX 1.4b format with header and body elements`

#### 5.2 — TM Lookup and Fuzzy Matching

**What**: Implement exact and fuzzy TM matching using source_hash for exact matches and pg_trgm for similarity scoring.

**Design**:

```typescript
// apps/api/src/services/tm.service.ts

interface TMMatch {
  id: string;
  sourceText: string;
  targetText: string;
  targetLanguage: string;
  matchPercentage: number;   // 100 = exact, <100 = fuzzy
  tmName: string;
  domain?: string;
  usageCount: number;
}

async function lookupTM(
  sourceText: string,
  sourceLanguageId: string,
  targetLanguageId: string,
  projectId: string,
  options?: { minMatchPercentage?: number; maxResults?: number },
): Promise<TMMatch[]> {
  const hash = computeSourceHash(sourceText);
  const minMatch = options?.minMatchPercentage ?? 70;
  const limit = options?.maxResults ?? 5;

  // Step 1: Exact match by source_hash
  // Step 2: Fuzzy match using pg_trgm similarity()
  //   SELECT *, similarity(source_text, $1) AS sim
  //   FROM tm_entry
  //   WHERE translation_memory_id IN (project's linked TMs ordered by priority)
  //     AND target_language_id = $2
  //     AND similarity(source_text, $1) >= $3
  //   ORDER BY sim DESC
  //   LIMIT $4

  // Merge exact + fuzzy, deduplicate, sort by match %
}

// Auto-populate TM: triggered when translation reaches "approved" state
async function addToTM(
  projectId: string,
  sourceText: string,
  targetText: string,
  sourceLanguageId: string,
  targetLanguageId: string,
  domain?: string,
): Promise<void> {
  // Find the first writable TM linked to this project
  // Upsert tm_entry (update target_text if source_hash matches, increment usage_count)
}
```

Requires PostgreSQL extension:
```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX idx_tm_entry_source_trgm ON tm_entry USING gin(source_text gin_trgm_ops);
```

**Testing**:
- `Integration: exact TM match returns matchPercentage 100`
- `Integration: fuzzy TM match for "Welcome to our app" returns match for "Welcome to our application" at ~85%`
- `Integration: TM lookup respects project TM priority order`
- `Integration: TM lookup filters by target language`
- `Integration: approving a translation auto-adds entry to writable TM`
- `Integration: TM entry usage_count increments on each exact match hit`
- `Unit: TM match percentage of 65% excluded when minMatchPercentage is 70`

#### 5.3 — TMX Import/Export

**What**: Implement TMX 1.4b file import and export conforming to the OASIS/GALA specification.

**Design**:

TMX structure mapping:
- `<header>` → TM metadata (creation tool, segmentation type, source language)
- `<body>` → contains `<tu>` elements
- `<tu>` → one tm_entry per `<tuv>` target language
- `<tuv xml:lang="...">` → language-specific text
- `<seg>` → the actual text content

```typescript
// Import: parse TMX XML → batch insert tm_entry rows
// Export: query tm_entry rows → generate TMX XML with proper header

interface TMXImportResult {
  entriesImported: number;
  entriesSkipped: number;   // duplicates
  languagePairs: Array<{ source: string; target: string; count: number }>;
}
```

**Testing**:
- `Fixture: import TMX 1.4b file with 500 entries creates 500 tm_entry rows`
- `Fixture: import TMX with multiple target languages creates entries per pair`
- `Fixture: export TM to TMX produces valid XML with correct header attributes`
- `Integration: round-trip import → export → import produces identical data`
- `Unit: TMX import skips entries where source_hash already exists (dedup)`

---

## Phase 6: Glossary & Terminology Management

### Purpose
Implement glossary/terminology management aligned with TBX v3 (ISO 30042), with automatic term enforcement during translation. After this phase, organizations can manage glossaries, enforce terminology across translations, and detect glossary violations via QA checks.

### Tasks

#### 6.1 — Glossary CRUD

**What**: Implement glossary creation, term management (concept-oriented with multi-language entries), and project linking.

**Design**:

```typescript
// API Routes
// POST   /api/v1/orgs/:orgSlug/glossaries                    — create glossary
// GET    /api/v1/orgs/:orgSlug/glossaries                    — list glossaries
// GET    /api/v1/orgs/:orgSlug/glossaries/:id                — get glossary with terms
// PATCH  /api/v1/orgs/:orgSlug/glossaries/:id                — update glossary settings
// DELETE /api/v1/orgs/:orgSlug/glossaries/:id                — delete glossary

// POST   /api/v1/orgs/:orgSlug/glossaries/:id/terms          — add term (concept with multi-lang entries)
// PUT    /api/v1/orgs/:orgSlug/glossaries/:id/terms/:termId   — update term
// DELETE /api/v1/orgs/:orgSlug/glossaries/:id/terms/:termId   — delete term

// Link to project:
// POST   /api/v1/orgs/:orgSlug/projects/:slug/glossaries      — { glossaryId, isEnforced }

interface CreateTermRequest {
  conceptId?: string;
  definition?: string;
  subjectField?: string;
  terms: Record<string, {         // keyed by BCP 47 tag
    term: string;
    pos?: string;                  // part of speech: noun, verb, adjective
    type?: 'preferred' | 'admitted' | 'deprecated';
    note?: string;
  }>;
}

// Example:
// {
//   "definition": "A secret token used to authenticate API requests",
//   "subjectField": "security",
//   "terms": {
//     "en-US": { "term": "API key", "pos": "noun", "type": "preferred" },
//     "de-DE": { "term": "API-Schlüssel", "pos": "noun", "type": "preferred" },
//     "fr-FR": { "term": "clé API", "pos": "noun", "type": "preferred" }
//   }
// }
```

**Testing**:
- `Integration: create glossary term with 3 language entries stores all in JSONB terms column`
- `Integration: get glossary returns terms with all language entries`
- `Integration: update term changes specific language entry without affecting others`
- `Integration: delete term removes entire concept entry`
- `Integration: link glossary to project with isEnforced=true`
- `Unit: term lookup by language returns only entries for that language`

#### 6.2 — Term Enforcement QA Check

**What**: Implement QA check that scans translations for glossary violations: missing required terms or use of deprecated terms.

**Design**:

```typescript
// apps/api/src/services/glossary.service.ts

interface GlossaryViolation {
  type: 'missing_term' | 'deprecated_term' | 'wrong_term';
  severity: 'warning' | 'error';
  expectedTerm: string;
  foundText?: string;
  glossaryName: string;
  conceptId?: string;
}

async function checkGlossaryCompliance(
  sourceText: string,
  targetText: string,
  sourceLanguageTag: string,
  targetLanguageTag: string,
  glossaryIds: string[],
): Promise<GlossaryViolation[]> {
  // 1. For each enforced glossary linked to the project:
  //    a. Find all terms where source language term appears in sourceText
  //    b. Check if the corresponding target language preferred term appears in targetText
  //    c. If missing → missing_term violation
  //    d. If deprecated variant found → deprecated_term violation
  //    e. Case-sensitivity governed by glossary_term.case_sensitive field
}
```

**Testing**:
- `Unit: source "Enter your API key" with target "Geben Sie Ihren API token ein" → missing_term violation (expected "API-Schlüssel")`
- `Unit: source without glossary terms → no violations`
- `Unit: source with glossary term and correct target term → no violations`
- `Unit: deprecated term in target text → deprecated_term violation`
- `Unit: case-insensitive glossary matches regardless of capitalization`
- `Integration: saving translation with enforced glossary runs check and stores results in qa_results JSONB`

#### 6.3 — TBX Import/Export

**What**: Implement TBX v3 (ISO 30042) import/export for glossary interchange with external CAT tools.

**Design**:

TBX structure mapping:
- `<conceptEntry>` → glossary_term row
- `<langSec xml:lang="...">` → terms JSONB key
- `<termSec>` → individual term within langSec
- `<term>` → the term text
- `<termNote type="partOfSpeech">` → pos field

**Testing**:
- `Fixture: import TBX v3 file with 50 concepts creates 50 glossary_term rows`
- `Fixture: export glossary to TBX produces valid XML conforming to ISO 30042`
- `Integration: round-trip import → export → import produces identical data`
- `Unit: TBX import maps DCA-compatible attributes correctly`

---

## Phase 7: Machine Translation Integration

### Purpose
Implement the multi-engine MT integration layer with provider adapters, smart routing, and the adaptive learning feedback loop. After this phase, users can machine-translate segments via multiple engines, the system selects the best engine per language pair, and reviewer corrections feed back to improve future suggestions.

### Tasks

#### 7.1 — MT Engine Interface and Adapters

**What**: Implement the abstract engine interface and concrete adapters for DeepL, OpenAI, Google Translate, and Anthropic.

**Design**:

```typescript
// apps/api/src/services/mt/engine.interface.ts

export interface TranslationRequest {
  sourceText: string;
  sourceLanguage: string;     // BCP 47
  targetLanguage: string;     // BCP 47
  glossaryTerms?: Array<{     // terms to enforce in output
    source: string;
    target: string;
  }>;
  context?: string;           // developer context for better translation
  formality?: 'formal' | 'informal' | 'default';
}

export interface TranslationResult {
  translatedText: string;
  engine: string;
  confidence: number;         // 0.0 to 1.0
  latencyMs: number;
  tokensUsed?: number;
  cost?: number;              // estimated cost in USD
}

export interface TranslationEngine {
  readonly name: string;
  readonly supportedPairs: Array<{ source: string; target: string }> | 'all';
  translate(request: TranslationRequest): Promise<TranslationResult>;
  translateBatch(requests: TranslationRequest[]): Promise<TranslationResult[]>;
  isAvailable(): Promise<boolean>;
}

// DeepL adapter: uses @deepl/translate SDK
// - Maps BCP 47 tags to DeepL language codes
// - Passes glossaryTerms as DeepL glossary entries
// - Uses formality parameter (supported for DE, FR, IT, ES, NL, PL, PT, RU, JA)

// OpenAI adapter: uses openai SDK with GPT-4o
// - System prompt includes glossary terms and context
// - Formality handled via system prompt instruction
// - Confidence estimated from response metadata

// Google Translate adapter: uses @google-cloud/translate
// - Maps BCP 47 tags to Google language codes
// - No glossary injection (applied post-hoc)

// Anthropic adapter: uses @anthropic-ai/sdk with Claude
// - Similar system prompt approach as OpenAI
// - Confidence estimated from response
```

**Testing**:
- `Integration (mocked): DeepL adapter translates "Hello" to German correctly`
- `Integration (mocked): OpenAI adapter includes glossary terms in system prompt`
- `Integration (mocked): adapter returns latency_ms from request timing`
- `Unit: DeepL adapter maps "pt-BR" BCP 47 to DeepL "PT-BR" format`
- `Unit: adapter with missing API key returns isAvailable() false`
- `Unit: translateBatch with 10 items calls translate 10 times (or batch API if supported)`

#### 7.2 — Multi-Engine Smart Routing

**What**: Implement the routing layer that selects the best MT engine per language pair based on configuration, availability, and historical quality.

**Design**:

```typescript
// apps/api/src/services/mt/router.ts

interface RouteDecision {
  engine: string;
  reason: string;   // "configured_priority" | "best_quality" | "only_available" | "fallback"
}

class MTRouter {
  constructor(
    private engines: Map<string, TranslationEngine>,
    private config: MTRouterConfig,
  ) {}

  async selectEngine(
    sourceLanguage: string,
    targetLanguage: string,
    organizationId: string,
  ): Promise<RouteDecision> {
    // 1. Get org's configured engine priorities from mt_engine_config
    // 2. Filter to engines that support this language pair
    // 3. Filter to engines that are currently available (isAvailable())
    // 4. If multiple candidates:
    //    a. Check historical quality scores from mt_correction data (avg edit distance)
    //    b. Select engine with lowest avg edit distance for this org + language pair
    //    c. If no history, use configured priority order
    // 5. If no engine available, throw MTUnavailableError
  }

  async translate(request: TranslationRequest, orgId: string): Promise<TranslationResult> {
    const decision = await this.selectEngine(request.sourceLanguage, request.targetLanguage, orgId);
    const engine = this.engines.get(decision.engine)!;
    const result = await engine.translate(request);
    return { ...result, engine: decision.engine };
  }
}
```

**Testing**:
- `Unit: router selects DeepL for en→de when configured as priority 1`
- `Unit: router falls back to OpenAI when DeepL is unavailable`
- `Unit: router selects engine with lowest historical edit distance when quality data exists`
- `Unit: router throws MTUnavailableError when no engine supports the language pair`
- `Integration: translate request via router logs engine selection decision`

#### 7.3 — MT Translation Worker

**What**: Implement the BullMQ worker that processes machine translation jobs for individual segments and batch operations.

**Design**:

```typescript
// apps/api/src/workers/mt-translate.worker.ts

interface MTJobData {
  type: 'single' | 'batch';
  organizationId: string;
  projectId: string;
  segments: Array<{
    translationId: string;
    sourceText: string;
    sourceLanguage: string;
    targetLanguage: string;
    context?: string;
    glossaryTerms?: Array<{ source: string; target: string }>;
  }>;
}

// Worker:
// 1. For each segment, call MTRouter.translate()
// 2. Update translation record: target_text, state="machine_translated", ai_data JSONB
// 3. Run glossary QA check on MT output
// 4. Store QA results in translation.qa_results
// 5. Auto-approve if confidence >= project's auto_approve threshold and no QA violations
// 6. Rate limit: max concurrent requests per engine (configurable, default 10)
// 7. Retry with exponential backoff on 429/5xx errors (max 3 retries)

// API endpoint to trigger MT:
// POST /api/v1/orgs/:orgSlug/projects/:projectSlug/translate
// Body: { languageTag: string, componentId?: string, scope: "untranslated" | "all" }
// Returns: { jobId: string, segmentCount: number }
```

**Testing**:
- `Integration (mocked): MT job translates 5 segments and updates translation state to machine_translated`
- `Integration (mocked): MT job stores engine name and confidence in ai_data JSONB`
- `Integration (mocked): MT job runs glossary check on output and stores violations in qa_results`
- `Integration (mocked): high-confidence translation auto-approved when auto_approve enabled`
- `Unit: worker retries on 429 with exponential backoff`
- `Unit: worker respects max concurrent request limit per engine`

#### 7.4 — Adaptive Learning Feedback Loop

**What**: Record MT corrections when human translators edit MT output, compute quality trends per engine/language pair, and use correction data to improve engine routing.

**Design**:

```typescript
// apps/api/src/services/mt/learning.service.ts

interface MTCorrection {
  organizationId: string;
  sourceText: string;
  mtOutput: string;
  correctedText: string;
  sourceLanguage: string;
  targetLanguage: string;
  engine: string;
  domain?: string;
  editDistance: number;     // Levenshtein distance
  peType: 'full' | 'light'; // ISO 18587 classification
  correctedBy: string;
}

// Triggered when: translation state transitions from machine_translated → translated/reviewed
// and the target_text differs from the MT output stored in ai_data

async function recordCorrection(correction: MTCorrection): Promise<void> {
  // 1. Store in audit_log with action "mt.correction_recorded"
  // 2. Store structured data for analytics:
  //    INSERT INTO audit_log (action, resource_type, changes) VALUES
  //    ('mt.correction_recorded', 'translation', {
  //      source_text, mt_output, corrected_text, engine, edit_distance, pe_type
  //    })
  // 3. Invalidate cached engine quality scores for this org + language pair
}

// PE type classification:
function classifyPostEdit(mtOutput: string, correctedText: string): 'full' | 'light' {
  const editDistance = levenshtein(mtOutput, correctedText);
  const maxLen = Math.max(mtOutput.length, correctedText.length);
  const changeRatio = editDistance / maxLen;
  return changeRatio > 0.3 ? 'full' : 'light';  // ISO 18587: >30% changes = full PE
}

// Quality trend query (used by router for engine selection):
async function getEngineQualityScore(
  organizationId: string,
  engine: string,
  sourceLanguage: string,
  targetLanguage: string,
  windowDays: number = 30,
): Promise<{ avgEditDistance: number; correctionCount: number; lightPeRatio: number }> {
  // Query audit_log for mt.correction_recorded entries in the window
  // Aggregate: AVG(edit_distance), COUNT(*), COUNT(pe_type='light') / COUNT(*)
}
```

**Testing**:
- `Integration: editing MT output and saving as "translated" records correction with edit distance`
- `Integration: correction classified as "light" when <30% of text changed`
- `Integration: correction classified as "full" when >30% of text changed`
- `Integration: getEngineQualityScore returns average edit distance over last 30 days`
- `Integration: engine with lower avg edit distance preferred by router after corrections accumulate`
- `Unit: levenshtein("Hello world", "Hello World") returns 1`
- `Unit: classifyPostEdit with identical strings returns "light" (edit distance 0)`

---

## Phase 8: Quality Assurance Engine

### Purpose
Implement the comprehensive QA checking system combining rule-based checks (placeholders, markup, punctuation) with ML-based quality estimation. After this phase, every translation is automatically QA-checked, and reviewers see prioritized issue lists.

### Tasks

#### 8.1 — Rule-Based QA Checks

**What**: Implement QA check suite for placeholder consistency, markup preservation, punctuation, length, and untranslated content.

**Design**:

```typescript
// apps/api/src/services/qa.service.ts

interface QACheckInput {
  sourceText: string;
  targetText: string;
  sourceLanguage: string;
  targetLanguage: string;
  metadata: {
    maxLength?: number;
    placeholders?: Array<{ name: string; format: string }>;
  };
  glossaryTerms?: Array<{ source: string; target: string }>;
}

interface QAIssue {
  type: string;
  severity: 'info' | 'warning' | 'error' | 'critical';
  message: string;
  details?: Record<string, unknown>;
  resolved?: boolean;
}

type QACheck = (input: QACheckInput) => QAIssue[];

const CHECKS: Record<string, QACheck> = {
  placeholder_mismatch: (input) => {
    // Extract placeholders from source ({{name}}, {0}, %s, %1$s, etc.)
    // Verify all appear in target
    // Return error for each missing placeholder
  },

  markup_mismatch: (input) => {
    // Extract HTML/XML tags from source
    // Verify matching tags in target (same tag names, same count)
    // Warning for reordered tags, error for missing tags
  },

  length_exceeded: (input) => {
    // If maxLength defined, check target length
    // Warning at 90% of limit, error at 100%
  },

  punctuation: (input) => {
    // Check trailing punctuation consistency (. ! ? ...)
    // Warning if source ends with "." but target doesn't
  },

  untranslated: (input) => {
    // Warning if targetText === sourceText (likely untranslated)
    // Exception: proper nouns, brand names, technical terms
  },

  double_space: (input) => {
    // Warning for double spaces in target text
  },

  leading_trailing_whitespace: (input) => {
    // Warning if target has leading/trailing whitespace different from source
  },
};

function runQAChecks(input: QACheckInput, enabledChecks?: string[]): QAIssue[] {
  const checks = enabledChecks
    ? Object.entries(CHECKS).filter(([name]) => enabledChecks.includes(name))
    : Object.entries(CHECKS);
  return checks.flatMap(([_, check]) => check(input));
}
```

**Testing**:
- `Unit: placeholder_mismatch detects missing {{name}} in target`
- `Unit: placeholder_mismatch allows reordered placeholders ({{a}} {{b}} → {{b}} {{a}})`
- `Unit: markup_mismatch detects missing </strong> tag in target`
- `Unit: length_exceeded returns error when target is 120 chars and maxLength is 100`
- `Unit: punctuation warns when source ends with "." but target ends with no punctuation`
- `Unit: untranslated warns when source and target are identical`
- `Unit: untranslated does not warn for single-word strings (likely brand names)`
- `Unit: QA checks return empty array for perfect translation`
- `Integration: saving a translation triggers QA checks and stores results in qa_results JSONB`

#### 8.2 — QA Check Worker and Auto-Run

**What**: Implement the BullMQ worker that runs QA checks on translations and the trigger mechanism that auto-runs checks on every translation update.

**Design**:

```typescript
// apps/api/src/workers/qa-check.worker.ts

interface QAJobData {
  type: 'single' | 'batch';
  translations: Array<{
    translationId: string;
    sourceText: string;
    targetText: string;
    sourceLanguage: string;
    targetLanguage: string;
    metadata: Record<string, unknown>;
  }>;
  projectId: string;
}

// Worker:
// 1. For each translation, run all enabled QA checks
// 2. Include glossary enforcement check (from Phase 6)
// 3. Update translation.qa_results JSONB with results
// 4. If any critical issues found on an auto-approved translation, revert state to "translated"

// Trigger: BullMQ event listener on translation state changes
// Also supports manual re-run via API:
// POST /api/v1/orgs/:orgSlug/projects/:projectSlug/qa/run
// Body: { scope: "all" | "untranslated" | "machine_translated", componentId?, languageTag? }
```

**Testing**:
- `Integration: translation update triggers QA check job automatically`
- `Integration: critical QA issue on auto-approved translation reverts state to "translated"`
- `Integration: manual QA run on project re-checks all translations and updates qa_results`
- `Integration: QA results endpoint returns issues grouped by severity`

#### 8.3 — QA Dashboard API

**What**: Implement API endpoints for viewing QA results, resolving issues, and filtering by severity/type.

**Design**:

```typescript
// GET /api/v1/orgs/:orgSlug/projects/:projectSlug/qa/summary
// Returns: { total, bySeverity: { critical: N, error: N, warning: N, info: N }, byType: { ... } }

// GET /api/v1/orgs/:orgSlug/projects/:projectSlug/qa/issues
// Query: severity?, type?, languageTag?, componentId?, resolved? (bool), page, perPage
// Returns: paginated list of translations with their QA issues

// POST /api/v1/orgs/:orgSlug/projects/:projectSlug/qa/issues/:translationId/resolve
// Body: { type: string }  — resolve a specific issue type on a translation
// Sets resolved=true on the matching qa_results entry
```

**Testing**:
- `Integration: QA summary returns correct counts per severity`
- `Integration: filter issues by severity="critical" returns only critical issues`
- `Integration: resolve issue updates qa_results JSONB to mark issue as resolved`
- `Integration: resolved issues excluded from summary counts`

---

## Phase 9: Workflow Engine

### Purpose
Implement the configurable workflow engine with drag-and-drop stage definitions, automatic task assignment, and multi-stage approval chains conforming to ISO 17100. After this phase, organizations can define custom translation workflows and translations progress through stages with assigned reviewers.

### Tasks

#### 9.1 — Workflow Template Management

**What**: Implement CRUD for workflow templates with JSONB stage definitions.

**Design**:

```typescript
// API Routes
// POST   /api/v1/orgs/:orgSlug/workflows           — create workflow template
// GET    /api/v1/orgs/:orgSlug/workflows           — list templates
// GET    /api/v1/orgs/:orgSlug/workflows/:id       — get template with stage definitions
// PUT    /api/v1/orgs/:orgSlug/workflows/:id       — update template
// DELETE /api/v1/orgs/:orgSlug/workflows/:id       — delete template

interface WorkflowStage {
  id: string;                          // unique within template
  name: string;
  type: 'auto' | 'human';
  config: AutoStageConfig | HumanStageConfig;
  requiredFor?: string[];              // risk levels that must pass this stage
}

interface AutoStageConfig {
  action: 'machine_translate' | 'qa_check' | 'tm_lookup';
  engine?: string;
}

interface HumanStageConfig {
  role: OrgRole;                       // minimum role required
  assigneeId?: string;                 // specific user, or null for any with role
  peType?: 'full' | 'light';          // ISO 18587 PE type hint
}

interface CreateWorkflowRequest {
  name: string;
  stages: WorkflowStage[];
}

// Example: ISO 17100-compliant workflow
// stages: [
//   { id: "mt", name: "Machine Translate", type: "auto", config: { action: "machine_translate" } },
//   { id: "pe", name: "Post-Edit", type: "human", config: { role: "translator", peType: "light" } },
//   { id: "review", name: "Review", type: "human", config: { role: "reviewer" } },
//   { id: "approve", name: "Final Approval", type: "human", config: { role: "manager" }, requiredFor: ["legal", "marketing"] }
// ]
```

**Testing**:
- `Integration: create workflow with 4 stages returns 201`
- `Integration: workflow stages stored as JSONB array`
- `Integration: update workflow replaces all stages`
- `Unit: workflow validation rejects duplicate stage IDs`
- `Unit: workflow validation rejects empty stages array`

#### 9.2 — Workflow Task Execution Engine

**What**: Implement the engine that advances translations through workflow stages, creating tasks and executing auto stages.

**Design**:

```typescript
// apps/api/src/services/workflow.service.ts

async function advanceWorkflow(translationId: string): Promise<void> {
  // 1. Get the workflow template assigned to this translation's project + language
  // 2. Get current workflow_task records for this translation
  // 3. Find the next incomplete stage
  // 4. If next stage is 'auto':
  //    a. Execute the auto action (enqueue MT job, run QA check, etc.)
  //    b. Mark task as completed
  //    c. Recurse to advance to next stage
  // 5. If next stage is 'human':
  //    a. Create workflow_task with status "pending"
  //    b. Assign to configured user or leave unassigned for role-based pickup
  //    c. Notify assignee (in future: email/Slack notification)
  // 6. If all stages complete:
  //    a. Transition translation state to "approved"
}

// Complete a human task:
// POST /api/v1/orgs/:orgSlug/projects/:slug/workflow/tasks/:taskId/complete
// Body: { decision: "approved" | "rejected" | "needs_work", comment?: string }
async function completeTask(
  taskId: string,
  decision: 'approved' | 'rejected' | 'needs_work',
  comment?: string,
): Promise<void> {
  // 1. Update workflow_task: status="completed", result JSONB with decision + comment
  // 2. If decision === "approved": advance to next stage
  // 3. If decision === "rejected": transition translation to "rejected" state
  // 4. If decision === "needs_work": transition translation back to "translated" state
}

// Task inbox:
// GET /api/v1/orgs/:orgSlug/workflow/tasks/mine
// Returns: tasks assigned to current user or matching their role, status="pending"
```

**Testing**:
- `Integration: new translation in project with workflow triggers auto MT stage`
- `Integration: after MT stage completes, human review task is created with status "pending"`
- `Integration: completing review task with "approved" advances to next stage`
- `Integration: completing review task with "rejected" sets translation state to "rejected"`
- `Integration: completing all stages sets translation state to "approved"`
- `Integration: task inbox returns only tasks for current user's role`
- `Unit: workflow with requiredFor skips approval stage for non-matching risk levels`

---

## Phase 10: Integrations & Continuous Localization

### Purpose
Implement VCS integration (GitHub, GitLab, Bitbucket), webhook delivery, and the continuous localization pipeline. After this phase, translations sync automatically with Git repositories on push/PR events, and external systems receive webhook notifications.

### Tasks

#### 10.1 — VCS Integration (GitHub)

**What**: Implement GitHub integration for bidirectional sync: pull source strings from repo, push translated files back.

**Design**:

```typescript
// apps/api/src/services/integrations/github.service.ts

interface GitHubIntegrationConfig {
  provider: 'github';
  repo: string;              // "org/repo"
  branch: string;            // "main"
  autoSync: boolean;
  autoPush: boolean;         // push translations on approval
  filePattern: string;       // "src/locales/{locale}/*.json"
  credentialsRef: string;    // vault reference for GitHub token
}

// Sync flow (pull):
// 1. GitHub webhook fires on push to configured branch
// 2. API receives webhook, validates signature (HMAC-SHA256)
// 3. Enqueue sync job
// 4. Worker: git diff to find changed localization files
// 5. For each changed file: parse and import (Phase 4 import pipeline)

// Push flow:
// 1. Translation approved → check if autoPush enabled
// 2. Export translations for the component's file format
// 3. Create branch: "ctl/update-{locale}-{timestamp}"
// 4. Commit translated file
// 5. Create PR with diff summary

// Webhook receiver:
// POST /api/v1/webhooks/github
// Validates X-Hub-Signature-256 header
```

**Testing**:
- `Integration (mocked): GitHub webhook with valid signature enqueues sync job`
- `Integration (mocked): GitHub webhook with invalid signature returns 401`
- `Integration (mocked): sync job imports changed JSON files from mock GitHub API response`
- `Integration (mocked): auto-push creates PR with translated file on mock GitHub API`
- `Unit: file pattern "src/locales/{locale}/*.json" correctly resolves to "src/locales/de-DE/common.json"`
- `Unit: webhook signature validation with correct secret passes`

#### 10.2 — Webhook Delivery System

**What**: Implement outbound webhook delivery for translation events (approved, imported, exported).

**Design**:

```typescript
// apps/api/src/workers/webhook-delivery.worker.ts

interface WebhookEvent {
  event: string;     // "translation.approved", "import.completed", "export.completed"
  timestamp: string;
  projectId: string;
  data: Record<string, unknown>;
}

// Delivery:
// 1. POST to configured URL with JSON body
// 2. Include X-CTL-Signature header (HMAC-SHA256 of body with webhook secret)
// 3. Retry on 4xx/5xx: 3 attempts with exponential backoff (1s, 10s, 60s)
// 4. Log delivery status in audit_log

// API:
// POST   /api/v1/orgs/:orgSlug/projects/:slug/webhooks        — create webhook
// GET    /api/v1/orgs/:orgSlug/projects/:slug/webhooks        — list webhooks
// GET    /api/v1/orgs/:orgSlug/projects/:slug/webhooks/:id/deliveries — recent delivery log
// DELETE /api/v1/orgs/:orgSlug/projects/:slug/webhooks/:id    — delete webhook
```

**Testing**:
- `Integration (mocked): approving translation triggers webhook delivery to configured URL`
- `Integration (mocked): webhook includes correct HMAC signature`
- `Integration (mocked): failed delivery retries 3 times with backoff`
- `Integration: delivery log records success/failure status and response code`
- `Unit: HMAC-SHA256 signature computation matches expected value`

#### 10.3 — CLI Tool for CI/CD

**What**: Implement a CLI tool for pulling source strings and pushing translations in CI/CD pipelines.

**Design**:

```bash
# CLI commands
ctl login --api-key <key>
ctl pull --project <slug> --language <tag> --output <dir> --format <format>
ctl push --project <slug> --source <dir> --format <format>
ctl status --project <slug>                # show translation progress
```

```typescript
// apps/cli/src/index.ts (new package in workspace)
// Uses Commander.js for CLI parsing
// Calls REST API endpoints from Phase 3-4

interface CLIConfig {
  apiUrl: string;
  apiKey: string;
  project?: string;
}
// Stored in ~/.ctl/config.json
```

**Testing**:
- `E2E: ctl push with JSON files creates translation units via API`
- `E2E: ctl pull downloads translated files in requested format`
- `E2E: ctl status shows progress table with language/percentage columns`
- `Unit: CLI validates API key format before making requests`

---

## Phase 11: Frontend — Translation Editor & Dashboard

### Purpose
Build the Next.js web application with the translation editor, project dashboard, progress visualization, and workflow task management. After this phase, translators can work in a full-featured web editor with TM suggestions, glossary enforcement, and QA issue display.

### Tasks

#### 11.1 — Dashboard and Project Overview

**What**: Build the main dashboard showing project list, progress bars per language, and recent activity.

**Design**:

React Server Components for data fetching:
```typescript
// apps/web/src/app/(dashboard)/projects/page.tsx
// Server component that fetches projects with progress stats

// apps/web/src/components/progress-dashboard/ProgressBar.tsx
interface ProgressBarProps {
  language: { tag: string; name: string; nativeName: string };
  translated: number;
  reviewed: number;
  approved: number;
  total: number;
}
// Stacked bar: untranslated (gray) | machine_translated (yellow) | translated (blue) | reviewed (indigo) | approved (green)
```

**Testing**:
- `E2E: dashboard shows all user's projects with correct progress percentages`
- `E2E: clicking a project navigates to project detail page`
- `E2E: progress bars display correct colors for each translation state`
- `Unit: ProgressBar renders correctly with 0% progress`
- `Unit: ProgressBar renders correctly with 100% progress`

#### 11.2 — Translation Editor

**What**: Build the segment-by-segment translation editor with side-by-side source/target, TM suggestions, glossary terms, and QA issue display.

**Design**:

```typescript
// apps/web/src/components/translation-editor/TranslationEditor.tsx

interface TranslationEditorProps {
  projectSlug: string;
  componentId: string;
  languageTag: string;
}

// Layout:
// ┌─────────────────────────────────────────────────────┐
// │ [Component dropdown] [Language dropdown] [Filter ▾] │
// ├────────────────────┬────────────────────────────────┤
// │ Source (en-US)      │ Target (de-DE)                │
// ├────────────────────┼────────────────────────────────┤
// │ Welcome to our     │ Willkommen bei unserer        │
// │ platform           │ Plattform                     │
// │                    │ [MT suggestion: DeepL 92%]    │
// │                    │ [TM match: 95% "Willkommen..."]│
// │                    │ [⚠ Glossary: use "Plattform"] │
// ├────────────────────┼────────────────────────────────┤
// │ Enter your API key │ [untranslated — click to edit] │
// │                    │                                │
// └────────────────────┴────────────────────────────────┘

// Features:
// - Keyboard navigation: Tab to next segment, Shift+Tab to previous
// - Ctrl+Enter to save and advance
// - Ctrl+Shift+M to request MT for current segment
// - Click TM suggestion to apply
// - QA issues shown inline with severity icons
// - Segment state shown as colored badge (untranslated, MT, translated, reviewed, approved)

// Real-time: Socket.IO for multi-user awareness
// - Show other users' cursors/locks on segments
// - Lock segment while being edited (optimistic, 60s timeout)
```

**Testing**:
- `E2E: editor loads segments for selected component and language`
- `E2E: editing target text and pressing Ctrl+Enter saves translation`
- `E2E: TM suggestion panel shows matches after loading a segment`
- `E2E: clicking TM suggestion fills target text field`
- `E2E: QA issue icons appear on segments with violations`
- `E2E: keyboard navigation Tab/Shift+Tab moves between segments`
- `Unit: segment lock prevents concurrent editing by two users`

#### 11.3 — Workflow Task Management UI

**What**: Build the reviewer task inbox, approval/rejection UI, and workflow progress visualization.

**Design**:

```typescript
// apps/web/src/app/(dashboard)/workflow/page.tsx
// Shows task inbox: pending tasks assigned to or available for current user

// apps/web/src/components/workflow-builder/WorkflowBuilder.tsx
// Drag-and-drop workflow template editor
// Stages represented as cards in a vertical pipeline
// Add stage: [+ Auto Stage] [+ Human Stage]
// Configure each stage via expandable panel
```

**Testing**:
- `E2E: reviewer sees pending tasks in inbox`
- `E2E: clicking task opens translation in editor with approve/reject buttons`
- `E2E: approving task advances workflow and removes task from inbox`
- `E2E: rejecting task returns translation to translator`
- `E2E: workflow builder creates template with 3 stages via drag-and-drop`

---

## Phase 12: Advanced AI Features & Polish

### Purpose
Implement the differentiating AI features: risk-based triage, cultural adaptation suggestions, terminology auto-discovery, and quality estimation scoring. Polish deployment, documentation, and performance. After this phase, the platform is production-ready with its full AI-native advantage.

### Tasks

#### 12.1 — Risk-Based Segment Triage

**What**: Implement the classifier that scores translation segments by risk level (low, medium, high, critical) and auto-approves low-risk content.

**Design**:

```typescript
// apps/api/src/services/mt/risk-classifier.ts

type RiskLevel = 'low' | 'medium' | 'high' | 'critical';

interface RiskAssessment {
  level: RiskLevel;
  score: number;        // 0.0-1.0
  factors: string[];    // ["contains_legal_term", "long_sentence", "brand_name_present"]
}

function assessRisk(
  sourceText: string,
  metadata: Record<string, unknown>,
  glossaryTerms: Array<{ term: string; domain?: string }>,
): RiskAssessment {
  let score = 0;
  const factors: string[] = [];

  // Heuristic factors:
  // +0.3: contains legal/medical domain glossary terms
  // +0.2: sentence length > 100 words
  // +0.2: contains brand names (from glossary with type="preferred")
  // +0.1: contains numbers/currency
  // +0.1: has placeholders (higher risk of formatting errors)
  // -0.2: is a simple UI label (< 5 words, no placeholders)
  // -0.1: has high TM match (>95% fuzzy match available)

  // Map score to level:
  // 0.0-0.3 → low (auto-approve candidate)
  // 0.3-0.5 → medium (translator review)
  // 0.5-0.7 → high (senior reviewer)
  // 0.7-1.0 → critical (manager approval required)
}
```

**Testing**:
- `Unit: simple UI label "OK" classified as low risk`
- `Unit: sentence with legal glossary term classified as high risk`
- `Unit: sentence with placeholder + brand name classified as medium risk`
- `Integration: low-risk MT translation auto-approved when auto_approve enabled`
- `Integration: high-risk MT translation routed to reviewer despite high confidence`

#### 12.2 — Cultural Adaptation Suggestions

**What**: Implement AI-powered suggestions for cultural issues beyond literal translation: idioms, humor, imagery, formality levels.

**Design**:

```typescript
// apps/api/src/services/mt/cultural-adaptation.ts

interface CulturalSuggestion {
  type: 'idiom' | 'humor' | 'imagery' | 'formality' | 'taboo' | 'format';
  severity: 'info' | 'warning';
  sourceSnippet: string;
  message: string;
  suggestion?: string;
}

async function analyzeCulturalFit(
  sourceText: string,
  targetText: string,
  sourceLanguage: string,
  targetLanguage: string,
): Promise<CulturalSuggestion[]> {
  // Uses LLM (OpenAI/Anthropic) with specialized prompt:
  // System: "You are a localization expert. Analyze the translation for cultural issues..."
  // Returns structured JSON with cultural flags
  // Cached per source+target hash to avoid redundant API calls
}
```

**Testing**:
- `Integration (mocked): English idiom "break a leg" flagged for German target`
- `Integration (mocked): currency format "$100" flagged for locale-specific formatting`
- `Integration: cultural suggestions stored in translation.ai_data JSONB`
- `Unit: repeated analysis of same source+target returns cached result`

#### 12.3 — Terminology Auto-Discovery

**What**: Analyze translated content to surface recurring terms that should be added to the glossary.

**Design**:

```typescript
// apps/api/src/services/glossary-discovery.service.ts

interface TermCandidate {
  term: string;
  language: string;
  frequency: number;         // how many times it appears across project
  consistencyScore: number;  // 0.0-1.0 — how consistently it's translated
  translationVariants: Array<{ text: string; count: number }>;
  suggestedEntry: {
    preferred: string;       // most common translation
    alternatives: string[];  // less common variants
  };
}

async function discoverTerms(
  projectId: string,
  sourceLanguage: string,
  targetLanguage: string,
  minFrequency?: number,
): Promise<TermCandidate[]> {
  // 1. Extract all multi-word expressions from source texts (NLP chunking)
  // 2. For each candidate, find all translations where it appears in source
  // 3. Check how consistently it's translated (same target term vs. multiple variants)
  // 4. Low consistency = glossary candidate (needs standardization)
  // 5. Filter by minimum frequency threshold
  // 6. Exclude terms already in linked glossaries
}

// API:
// GET /api/v1/orgs/:orgSlug/projects/:slug/glossary-suggestions
// POST /api/v1/orgs/:orgSlug/projects/:slug/glossary-suggestions/:id/accept  — adds to glossary
```

**Testing**:
- `Integration: project with "API key" translated inconsistently as "API-Schlüssel" (8x) and "API-Token" (3x) surfaces as candidate`
- `Integration: accepting suggestion creates glossary term with preferred translation`
- `Integration: terms already in glossary excluded from suggestions`
- `Unit: consistency score of 1.0 when term always translated the same way`
- `Unit: consistency score below threshold when multiple variants exist`

#### 12.4 — Production Deployment Configuration

**What**: Create production Docker images, health monitoring, and deployment documentation.

**Design**:

Multi-stage Dockerfile:
```dockerfile
# Dockerfile.api
FROM node:22-alpine AS builder
WORKDIR /app
COPY pnpm-lock.yaml pnpm-workspace.yaml package.json ./
COPY packages/shared/package.json packages/shared/
COPY apps/api/package.json apps/api/
RUN corepack enable && pnpm install --frozen-lockfile
COPY packages/shared/ packages/shared/
COPY apps/api/ apps/api/
RUN pnpm --filter @ctl/shared build && pnpm --filter @ctl/api build

FROM node:22-alpine AS runner
WORKDIR /app
COPY --from=builder /app/apps/api/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
ENV NODE_ENV=production
EXPOSE 3001
CMD ["node", "dist/index.js"]
```

Production `docker-compose.prod.yml`:
```yaml
services:
  api:
    image: ctl-api:latest
    deploy:
      replicas: 2
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3001/health"]
      interval: 30s
      timeout: 10s
      retries: 3
  # ... postgres, redis, web with production configs
```

**Testing**:
- `Integration: production Docker build completes without errors`
- `Integration: production container starts and health check passes`
- `Integration: production container handles graceful shutdown on SIGTERM`
- `E2E: full docker-compose.prod.yml stack starts and serves API + web`

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Project Scaffolding ─── required by everything
    │
Phase 2: Authentication & Multi-Tenancy  ─── requires Phase 1
    │
Phase 3: Project & Translation Core      ─── requires Phase 2
    │
    ├── Phase 4: File Import/Export       ─── requires Phase 3
    │       │
    ├── Phase 5: Translation Memory       ─── requires Phase 3
    │       │
    └── Phase 6: Glossary & Terminology   ─── requires Phase 3
            │
Phase 7: Machine Translation Integration ─── requires Phases 3, 5, 6
    │
Phase 8: Quality Assurance Engine         ─── requires Phases 3, 6, 7
    │
Phase 9: Workflow Engine                  ─── requires Phases 3, 7, 8
    │
Phase 10: Integrations & CI/CD           ─── requires Phases 3, 4
    │
Phase 11: Frontend — Editor & Dashboard  ─── requires Phases 3, 5, 6, 7, 8, 9
    │
Phase 12: Advanced AI & Polish           ─── requires Phases 7, 8, 11
```

**Parallelism opportunities:**
- Phases 4, 5, and 6 can be developed concurrently after Phase 3
- Phase 10 can be developed concurrently with Phases 7-9 (after Phase 4)
- Phase 11 frontend work can begin (scaffolding, dashboard) during Phases 7-9, with full editor integration after Phase 9

---

## Definition of Done (per phase)

1. All tasks in the phase are implemented.
2. All unit tests pass (`pnpm test`).
3. All integration tests pass (with real PostgreSQL and Redis via docker-compose).
4. ESLint passes with zero errors (`pnpm lint`).
5. TypeScript type-checking passes with strict mode (`pnpm typecheck`).
6. Docker build succeeds for affected containers.
7. New API endpoints appear in auto-generated OpenAPI spec at `/docs`.
8. Database migrations created and tested (up and down).
9. New environment variables documented in `.env.example`.
10. Audit logging covers all new data mutations.
11. No `any` types in new code.
12. Feature works end-to-end with manual verification.
