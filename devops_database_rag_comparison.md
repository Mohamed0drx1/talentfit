# RAG DevOps and Database Handoff

## Purpose and comparison scope

This report compares the current `Talenfit` checkout with the local
`transcendence` reference for the AI-service RAG setup. It identifies what
Backend/database and DevOps need to deliver, gives the relevant file paths and
line locations, and lists relevant files present in the reference but absent
from Talenfit.

The Talenfit checkout is on branch `modryouc/ai-service` and was clean when
checked. The `transcendence` directory at the compared path is not a Git
checkout, so this is a file-to-file comparison of the local copies, not a
comparison of commits or remote branches. Line numbers below are current
locations in those local files; they may change after edits.

## Summary

Talenfit already has:

- Ollama with a persistent model volume in development and production Compose.
- Nomic embedding settings in the AI service.
- The four DevOps Markdown documents common to both checkouts.
- A blank `DATABASE_URL` entry in the AI-service example environment file.
- A mounted PostgreSQL initialization directory and Backend-owned migration
  infrastructure.

Talenfit is **not yet ready for RAG database ingestion**:

1. Both Talenfit Compose files use `postgres:18-alpine`, not a PostgreSQL image
   with pgvector installed.
2. Talenfit's PostgreSQL initialization SQL does not enable the `vector`
   extension.
3. Talenfit has no RAG database migration and no RAG models in Prisma.
4. The AI-service database connection is blank by design and no dedicated
   least-privilege RAG database role is provisioned.
5. Talenfit's corpus is missing the reference's `rest-api-design.md`.
6. The Transcendence reference itself has a schema inconsistency: its Prisma
   model says `vector(384)`, while its later SQL migration changes the database
   column to `vector(768)`. Backend must correct or intentionally omit that
   Prisma mapping before using it as a template.

## Ownership and expected deliverables

### Backend / database owner

Backend owns the schema and versioned migrations. It should:

1. Decide the migration sequence appropriate for Talenfit's existing migration
   history and database state. Create the final RAG schema with
   `rag_documents`, `rag_chunks`, indexes, and `rag_chunks.embedding` as
   `vector(768)`.
2. Ensure the `vector` extension is available before the migration creates the
   vector column/index. Coordinate extension creation with DevOps if the DB
   role that runs Prisma migrations cannot create extensions.
3. Match the AI service's SQL contract: generated UUID IDs; expected columns;
   unique (`title`, `topic`) and (`document_id`, `chunk_index`) constraints;
   topic and cosine-similarity indexes; chunk metadata JSONB; cascading
   document-to-chunk delete.
4. Provision or coordinate a dedicated AI-service database role with
   `CONNECT`, schema `USAGE`, and `SELECT`, `INSERT`, `UPDATE`, and `DELETE`
   on the RAG tables. The AI service should not need `CREATE` privileges or
   permission to manage extensions. Decide who provisions the role/password
   with DevOps; the current init script only provisions `APP_DB_USER`.
5. Apply the migration in the shared development environment and tell the team
   the migration version and how to verify the extension, table, column type,
   indexes, and grants.
6. If Prisma models are retained, make `RagChunk.embedding` match the final
   `vector(768)` type. The reference schema currently has a stale
   `Unsupported("vector(384)")` mapping. Alternatively, document why the
   service-owned SQL tables are intentionally omitted from Prisma models.

The reference's second migration truncates all rows in `rag_chunks` before
changing the vector dimension. That is destructive to stored embeddings. Do
not apply it blindly to a Talenfit database; Backend must choose migrations
appropriate to whether the target database is fresh, partially migrated, or
already contains RAG data. Re-ingest documents after any dimension change.

### DevOps owner

DevOps owns PostgreSQL runtime support, networking, and secret/configuration
delivery. It should:

1. Use a PostgreSQL image that includes pgvector in **both** Talenfit Compose
   environments and ensure the installed extension version supports the
   chosen cosine index.
2. Enable `vector` during PostgreSQL initialization with a sufficiently
   privileged database role, or coordinate an equivalent safe extension
   installation with Backend. Keep the init operation repeatable.
3. Configure the AI service's private `DATABASE_URL` through the approved
   environment/secret mechanism. Inside Compose, it must address the database
   by service DNS name (normally `db`), not `localhost`. Never commit the
   password or share it in chat.
4. Ensure the AI service and database share a reachable Docker network. Add
   database-health startup ordering or otherwise ensure the service/one-off
   ingestion command waits until PostgreSQL is ready. Both compared Compose
   files currently order AI service after Ollama, but not after the database.
5. Keep the existing Ollama volume, confirm
   `nomic-embed-text:v1.5` is pulled into it, and verify Ollama is healthy.
   The health check only confirms that Ollama responds; it does not download
   the model. The model pull command is in the reference deployment handoff.
6. Ensure DevOps knowledge files are available at runtime. Talenfit development
   Compose mounts `apps/ai-service/documents`; the AI-service Dockerfile copies
   that folder into the image for production.
7. Give the team a safe verification procedure for AI database connectivity
   and model availability without printing secrets.

### AI-service owner

The AI service consumes the database; it must not create or migrate its
schema. The AI owner should:

- Keep the required columns, permissions, `DATABASE_URL`, and 768-dimensional
  vector contract documented.
- Supply valid Markdown corpus files and run ingestion only after Backend and
  DevOps confirm their prerequisites.
- Verify first ingestion indexes documents and a repeat run skips unchanged
  documents; then test a grounded and an unsupported RAG question.

## File-by-file comparison

| Area | Talenfit: current file and lines | Transcendence: reference file and lines | Finding / action |
|---|---|---|---|
| Development PostgreSQL image | [`compose.dev.yaml`](../Talenfit/compose.dev.yaml), line 196 | [`compose.dev.yaml`](../transcendence/compose.dev.yaml), line 183 | Talenfit uses `postgres:18-alpine`; reference uses `pgvector/pgvector:pg18`. DevOps must provide pgvector in Talenfit. |
| Production PostgreSQL image | [`compose.prod.yaml`](../Talenfit/compose.prod.yaml), line 137 | [`compose.prod.yaml`](../transcendence/compose.prod.yaml), line 107 | Same mismatch as development; update/agree on the production image too. |
| PostgreSQL extension initialization | [`00-init.sql`](../Talenfit/infrastructure/postgres/init/00-init.sql), line 8 | [`00-init.sql`](../transcendence/infrastructure/postgres/init/00-init.sql), lines 8–11 | Both enable `pgcrypto`; only the reference adds `CREATE EXTENSION IF NOT EXISTS vector;` at line 11. |
| PostgreSQL role bootstrap | [`00-init.sh`](../Talenfit/infrastructure/postgres/init/00-init.sh), lines 7–59 | [`00-init.sh`](../transcendence/infrastructure/postgres/init/00-init.sh), lines 7–59 | Files are identical. They create `APP_DB_USER` (lines 27–37) and grant it database/schema `CREATE` (lines 48–49); neither creates the separate least-privilege AI role described by the RAG contract. |
| PostgreSQL wrapper | [`entrypoint.sh`](../Talenfit/infrastructure/postgres/entrypoint.sh), lines 10–21 | [`entrypoint.sh`](../transcendence/infrastructure/postgres/entrypoint.sh), lines 10–18 | Talenfit adds PostgreSQL log-directory setup and passes `"$@"` to the server. These are unrelated to RAG; preserve them rather than replacing the wrapper wholesale. |
| Prisma RAG models | [`schema.prisma`](../Talenfit/apps/backend/prisma/schema.prisma), ends at line 297 without RAG models | [`schema.prisma`](../transcendence/apps/backend/prisma/schema.prisma), `RagDocument` lines 227–241 and `RagChunk` lines 243–255 | Models exist only in the reference. Its `RagChunk.embedding` is `Unsupported("vector(384)")` at line 248 and conflicts with its final migration; Backend must resolve this before adopting the mapping. |
| Initial RAG migration | No matching migration under Talenfit `apps/backend/prisma/migrations/` | [`migration.sql`](../transcendence/apps/backend/prisma/migrations/20261207052500_add_rag_vector_tables/migration.sql), lines 1–43 | Reference creates the extension, tables, constraints, and indexes, but initially declares `vector(384)` at line 21. Backend should use/adapt it only as part of a migration plan ending in `vector(768)`. |
| Nomic dimension migration | No matching migration under Talenfit `apps/backend/prisma/migrations/` | [`migration.sql`](../transcendence/apps/backend/prisma/migrations/20261211031000_migrate_rag_embeddings_nomic_v1_5/migration.sql), lines 1–12 | Reference drops the vector index, truncates chunks at line 4, alters to `vector(768)` at lines 6–8, and recreates the index. This deletes stored chunks and needs Backend approval plus document re-ingestion. |
| AI-service database config | [`.env.example`](../Talenfit/apps/ai-service/.env.example), line 7 | [`.env.example`](../transcendence/apps/ai-service/.env.example), line 12 | Talenfit correctly leaves `DATABASE_URL` blank with guidance at lines 4–7. Reference has a placeholder URL, not a real credential; do not copy it as-is. DevOps/Backend still need to supply a private working value and provision the referenced role. |
| RAG schema contract | [`backend-rag-database-requirements.md`](../Talenfit/documents/AI/backend-rag-database-requirements.md), lines 3–17 and 47–57 | [`backend-rag-database-requirements.md`](../transcendence/documents/AI/backend-rag-database-requirements.md), lines 1–20 and 45–64 | Talenfit's contract specifies Backend ownership and `vector(768)`. The reference adds a migration handoff and explicit re-ingestion after the dimension change. |
| DevOps corpus | Talenfit `apps/ai-service/documents/devops/` contains CI-CD, Docker, Kubernetes, Linux, and README | Reference folder contains those plus [`rest-api-design.md`](../transcendence/apps/ai-service/documents/devops/rest-api-design.md), frontmatter lines 1–4 | One reference source file is absent in Talenfit. Decide whether REST API design belongs in the Talenfit demo corpus; if yes, add this file and validate its license/frontmatter. |
| AI deployment handoff | No matching file in Talenfit `documents/AI/` | [`rag-devops-deployment-handoff.md`](../transcendence/documents/AI/rag-devops-deployment-handoff.md), lines 1–97 | Reference-only operational notes cover persistent Ollama storage, manual model pull, network/runtime setup, and dev/prod document delivery. |
| Database implementation handoff | No matching file in Talenfit `documents/AI/` | [`rag-database-implementation-handoff.md`](../transcendence/documents/AI/rag-database-implementation-handoff.md), lines 1–120 | Reference-only copy-ready record of migrations and schema. It contains a correct 768 type in its Prisma example at line 106, but the actual reference `schema.prisma` is stale at line 248; treat the handoff and schema as inconsistent until Backend reconciles them. |

## Reference-only files relevant to this work

These paths exist in the local Transcendence tree but not in Talenfit:

1. `apps/backend/prisma/migrations/20261207052500_add_rag_vector_tables/migration.sql`
2. `apps/backend/prisma/migrations/20261211031000_migrate_rag_embeddings_nomic_v1_5/migration.sql`
3. `documents/AI/rag-database-implementation-handoff.md`
4. `documents/AI/rag-devops-deployment-handoff.md`
5. `apps/ai-service/documents/devops/rest-api-design.md`

The reference also has `documents/AI/rag-implementation-progress.md` and
`documents/AI/rag_interview_preparation.md`; they are status/product notes,
not required DevOps or database implementation files.

## Recommended handoff order

1. **Backend:** confirm the target migration strategy and final `vector(768)`
   schema; resolve the Prisma model discrepancy; provision and verify the
   AI-service role/grants.
2. **DevOps:** switch both DB environments to a pgvector-capable image, enable
   the extension safely, inject the AI service's private database URL, and
   confirm network/model readiness.
3. **AI owner:** verify the chosen corpus is present; run ingestion twice;
   demonstrate stored documents/chunks, a sourced grounded answer, and an
   unsupported answer.
4. **Team:** record migration version, successful checks, and any remaining
   integration gaps. Do not call RAG integrated based only on a healthy
   PostgreSQL container.

Do not copy the full Transcendence Compose files into Talenfit: they contain
other team changes. Apply only the relevant RAG changes to the corresponding
Talenfit files, with Backend and DevOps reviewing their owned areas.
