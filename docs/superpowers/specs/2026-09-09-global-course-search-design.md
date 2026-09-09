# Global course search and retrieval learning path — design

**Date:** 2026-09-09
**Status:** approved (design); implementation plan not yet written
**Project:** The Algorithm — global search over readable teaching lessons

---

## 1. Why this exists

Learners can currently navigate the curriculum by section, month or part, and
lesson title. That works when they remember where a concept was introduced. It
does not help when they remember an idea but not its wording or location.

The product goal is a global course search bar that accepts an explicit query,
returns relevant teaching lessons, shows the best matching passage from each
lesson, and links directly to that passage. It is search, not chat: the public
application will not generate answers.

A second goal is educational. The implementation should expose the core ideas
in semantic search, hybrid retrieval, reranking, RAG, tool calling, agents,
evaluation, and observability instead of hiding them behind a retrieval or
agent framework. Projects 1–3 power the public feature. Projects 4–6 are
development-only CLI exercises built on the same retrieval core.

### The overriding constraints

1. **A search request may use only lessons the current user can read.** No
   result, excerpt, score, candidate count, or other relevance signal may be
   derived from an inaccessible lesson.
2. **Searchable course material comes only from reviewed, published teaching
   lessons.** Drafts, transcripts, notes, reviews, exams, quizzes, and user notes
   are excluded.
3. **Postgres remains the source of truth.** The search index is replaceable
   derived data, never an alternate content-authoring path.
4. **The public feature remains search-only.** RAG, tools, and the agent loop do
   not receive public routes or UI.

The repository-wide source-fidelity rule in `AGENTS.md` continues to apply.
Evaluation questions and explanations must be traceable to the published
lesson and its `source_ref`; missing source support must be under-claimed.

---

## 2. Scope

### Public product

- A global search field in the existing sidebar, below learner progress.
- The same field inside the mobile lessons drawer.
- Explicit submission to `/search?q=...`; no search-as-you-type.
- Search over published `kind='lesson'` rows the current visitor can read.
- One ranked result per lesson.
- The best passage excerpt, its heading and curriculum location.
- Up to two additional matches expandable under the same lesson.
- A direct link to the matching top-level lesson block.
- Clear initial, empty, degraded, quota-exhausted, and failure states.
- Keyboard and mobile accessibility.

### Development-only learning surface

An opt-in CLI reuses the production retrieval functions and Cloudflare client:

```text
pnpm search:lab rag
pnpm search:lab tools
pnpm search:lab agent
```

The CLI has no application route and is not bundled into the browser.

### Explicitly out of scope

- Public generated answers, chat, or conversational history.
- Search history, saved searches, personalization, and recommendations.
- Reviews, exams, quiz questions or explanations, notes, drafts, transcripts,
  and media OCR.
- Autosuggest, search-as-you-type, filters, facets, advanced syntax, and
  pagination.
- Side-effecting tools, publishing tools, unrestricted SQL, or user-data tools.
- Cloudflare Vectorize or another dedicated vector database.
- Multiple embedding providers or local Ollama support in the first version.
- A public or multi-agent orchestration system.

---

## 3. Decisions and rationale

| Decision | Rationale |
|---|---|
| Neon Postgres + `pgvector` stores the index | The corpus is small, Postgres is already authoritative, and this teaches vector and lexical retrieval without another datastore |
| Cloudflare Workers AI supplies model inference | Its hosted embeddings, reranker, and tool-capable generation models cover all six projects and can be called from the deployed Next.js server |
| Direct provider and retrieval functions, no LangChain-style framework | The educational goal is to see embedding, retrieval, fusion, reranking, tool dispatch, and iteration directly |
| Explicit form submission | Avoids an embedding call per keystroke and produces stable, shareable URLs |
| Structural chunks | Headings and authored block boundaries carry meaning that arbitrary fixed-token slices discard |
| One result per lesson | Prevents one lesson with several matches from crowding out the curriculum |
| Current authorization precedes content retrieval | Preserves `canRead()` as the auditable access rule and prevents gated prose from entering server results before authorization |
| Search revisions invalidate derived rows | A stale excerpt disappears immediately after searchable body or metadata changes, even when reindexing is delayed or fails |
| Lexical fallback | Search remains useful if Cloudflare is unavailable or its free allocation is exhausted |
| RAG/tools/agent are CLI-only | They teach the concepts without adding probabilistic control flow to a deterministic search feature |
| Pseudonymous learner telemetry | Supports per-learner usage analysis without copying raw Neon Auth IDs into the event store |

---

## 4. Architecture

```text
                                Cloudflare Workers AI
                              ┌──────────┼───────────┐
                              │          │           │
                         embeddings   reranker   lab-only LLM
                              ▲          ▲           ▲
                              └──────┬───┴───────────┘
                                     │ server-only REST client
                                     │
Sidebar form ──GET /search?q=...──► Next.js search page
                                     │
                         build access context
                                     │
                         readable teaching-lesson IDs
                                     │
                      ┌──────────────┴──────────────┐
                      │                             │
               Postgres FTS                  pgvector search
                      │                             │
                      └──────────────┬──────────────┘
                                     │ RRF
                                     ▼
                              optional reranker
                                     │
                           group passages by lesson
                                     │
                       excerpts + exact lesson anchors
                                     │
                              search event record
```

### Units and boundaries

| Unit | Responsibility | Depends on |
|---|---|---|
| Search chunker | Blocks to coherent plain-text passages and block ranges | Existing block vocabulary only |
| Anchor helper | Deterministic DOM IDs from lesson ID and block position | Lesson ID, block index |
| Search index writer | Replace derived rows for one search revision | Chunker, database, embedding client |
| Cloudflare AI client | Authentication, timeouts, batching, response validation, typed errors | Cloudflare REST API |
| Lexical retriever | PostgreSQL full-text candidates | Readable lesson IDs, query |
| Vector retriever | Cosine-similarity candidates | Readable lesson IDs, query embedding |
| Rank fusion | Deterministic Reciprocal Rank Fusion | Two ranked candidate lists |
| Reranker | Query/passage second-stage scoring | Cloudflare client |
| Result grouper | One lesson result with at most three passages | Ranked passages |
| Search page | Validate request, authorize, orchestrate and render | Search service |
| Search event writer | Privacy-reduced operational event | Search outcome, HMAC service |
| Learning harness | RAG, read-only tools and bounded agent loop | Same search service and AI client |

Retrieval units return typed values and contain no React. The search page does
not issue raw SQL or call Cloudflare directly. Provider model IDs live in
configuration, not scattered through the retrieval pipeline.

---

## 5. Searchable corpus and chunking

Only the live title, heading, description, and `body` of rows satisfying both
conditions are indexable:

```text
status = 'published'
kind   = 'lesson'
```

Indexing excludes `body_draft`, `source_ref_draft`, quiz tables, notes, review
rows, exam rows, transcripts, and source-note files.

### Structural chunking rules

- `h3` and `h4` start new conceptual regions and provide heading context.
- Adjacent paragraphs, lists, callouts, key/value rows, and flip-card content
  are combined while they form a coherent passage under the same heading.
- The lesson title and description plus the current heading are included in
  each chunk's retrieval text so a passage is not embedded without its course
  context. The displayed excerpt remains passage text rather than repeating
  that metadata.
- `figures` and `flipHint` blocks contribute no searchable text.
- A soft size target prevents unusually large passages, but the chunker splits
  at top-level block boundaries rather than at an arbitrary token count.
- Every chunk records its inclusive start/end block positions and anchors to
  its first contributing block.
- Plain text is obtained through the established inline/block vocabulary; no
  HTML parsing occurs in the query path.

Chunking is a pure, deterministic function. The same body and configuration
must produce byte-identical text, ranges, hashes, and anchors.

### Exact anchors

`BlockRenderer` already receives `lessonId`. It will apply an ID derived from
the lesson ID and top-level block position to each rendered block:

```text
lesson-{lessonId}-block-{blockIndex}
```

A result URL therefore has the form:

```text
/lesson/m1-04#lesson-m1-04-block-12
```

The target receives appropriate `scroll-margin` and focus behavior. An anchor
is stable for a particular published search revision. If editing changes the
block sequence, the regenerated index produces the new current anchor; stale
rows cannot match because of the revision invariant below.

---

## 6. Data model

### Lesson search revision

Add `search_revision integer not null default 0` to `lessons`. Every operation
that replaces the live `body` or changes searchable live metadata (`title`,
`heading`, or `desc`) increments it in the same database statement or atomic
batch. Draft-only writes, non-searchable metadata edits, access changes, and
status changes do not increment it.

### Derived search chunks

Conceptual schema:

```text
lesson_search_chunks
  id                 uuid primary key
  lesson_id          text not null references lessons(id) on delete cascade
  search_revision    integer not null
  ord                integer not null
  start_block         integer not null
  end_block           integer not null
  anchor              text not null
  heading             text not null
  content             text not null
  retrieval_text      text not null
  content_hash        text not null
  search_vector       tsvector not null
  embedding           vector(768)
  embedding_profile   text
  indexed_at          timestamptz not null
```

Required constraints and indexes:

- Unique `(lesson_id, search_revision, ord)`.
- Check non-negative ordering and `end_block >= start_block`.
- GIN index on `search_vector`.
- Cosine `pgvector` index introduced during Project 1 after the exact-search
  baseline is measured. With this corpus, exact vector scan remains a valid
  evaluation baseline; ANN is learned and measured rather than assumed useful.
- Indexes supporting lesson/revision replacement and joins.

The embedding profile identifies provider, model, dimensions, and a local
configuration version. An embedding is usable only when it matches the active
profile. Changing the embedding model or dimensions requires an explicit full
reindex; vectors from different profiles are never compared.

### Search events

Conceptual schema:

```text
search_events
  id                    uuid primary key
  request_id            uuid not null
  occurred_at           timestamptz not null
  access_class          text not null
  user_key              text
  identity_key_version  integer not null
  query_hash            text not null
  query_length          integer not null
  stages                jsonb not null
  model_ids             jsonb not null
  candidate_counts      jsonb not null
  result_lesson_ids     jsonb not null
  timings_ms             jsonb not null
  degradation            text
  error_category         text
```

`user_key` is `HMAC-SHA256(Neon user ID, SEARCH_LOG_SECRET)` for authenticated
visitors and `null` for anonymous visitors. `query_hash` applies the same keyed
construction to the normalized query. Raw user IDs, emails, IP-derived
fingerprints, raw queries, snippets, lesson prose, notes, and generated answers
are not stored in this table.

Events expire after 30 days. A daily authenticated retention endpoint deletes
older rows; deployment scheduling invokes it with a dedicated cron secret.
Secret rotation increments `identity_key_version` and intentionally breaks
cross-version identity correlation.

---

## 7. Authorization and privacy

The search page is dynamic because results depend on the current session and
entitlements. It must not use a shared result cache.

For every request:

1. Read current lesson metadata without bodies.
2. Build the existing access context once.
3. Keep only `kind='lesson'` metadata for which `canRead()` returns true.
4. Pass those lesson IDs into lexical and vector SQL queries.
5. Select chunk content only inside that filtered query.
6. Defensively join `lessons` and require `status='published'`, `kind='lesson'`,
   and `lesson_search_chunks.search_revision = lessons.search_revision`.

Filtering retrieved candidates after an unrestricted chunk query is forbidden:
the gated prose would already have crossed the authorization boundary. A user
with no readable lesson IDs receives an empty result without querying chunk
content.

Cloudflare receives the normalized query for embedding/reranking and published
readable passages for reranking. Batch indexing sends published teaching
passages. No draft, quiz, note, user identifier, entitlement, or email is sent
to Cloudflare.

Provider credentials, the HMAC secret, and the retention cron secret are
server-only environment variables. `.env.example` documents names and safe
descriptions but contains no values.

---

## 8. Query and ranking flow

### Validation

- Normalize Unicode and whitespace without changing meaningful ICT terms.
- Accept 2–300 normalized characters.
- Empty or absent `q` renders the initial search page without retrieval.
- Invalid input renders a user-facing validation message before any model call.
- Use a per-request timeout and bounded candidate counts.

### Candidate generation

The independent retrievers expose comparable typed results but keep their own
native scores:

```text
keywordSearch(query, readableLessonIds, limit = 30)
semanticSearch(queryVector, readableLessonIds, limit = 30)
```

Lexical retrieval uses PostgreSQL full-text search and ranking. Semantic
retrieval uses cosine distance against the active 768-dimensional embedding
profile. Native lexical and vector scores are not averaged because their scales
are unrelated. Each retriever caps the number of passages contributed by one
lesson before fusion so repeated title/context matches cannot crowd every other
lesson out of the candidate set.

### Fusion and reranking

Reciprocal Rank Fusion combines the two ordered lists using a documented,
configurable constant and stable tie-breaking. The initial candidate set is
bounded before it is sent to Cloudflare's reranker.

Reranking uses the query and candidate passage text, then returns a new passage
order. The application validates response indexes and scores; malformed or
partial responses do not silently reorder unrelated candidates.

### Lesson grouping

After passage ranking:

- Group by lesson ID.
- The highest-ranked passage supplies the lesson's primary score and excerpt.
- Keep at most three passages per lesson.
- Return at most ten lessons.
- Preserve deterministic ordering for equal scores.
- Do not expose internal similarity or reranker scores to learners.

Lexical terms may be highlighted only through safe React text nodes. Semantic
matches do not invent highlighted phrases.

---

## 9. Public user experience

The persistent desktop sidebar places the search form below the existing
progress display and above the lesson navigation. On mobile it appears in the
opened lessons drawer. Both submit to the same URL and close the drawer after
navigation.

The results page contains:

- The submitted query and a reusable search form.
- A concise result count/status line.
- One result per lesson with section/month or part, lesson title, heading, and
  primary excerpt.
- A normal link to the primary exact anchor.
- An accessible disclosure control for up to two additional passages.
- No-result guidance that suggests trying a shorter or more exact course term.
- A restrained notice when lexical fallback was used.

The page uses the established site styling and shared `SiteLoader` for route
boundaries. It does not add a second navigation system or a route-specific
spinner. Search remains available only in the public shell; the admin console
keeps its separate chrome.

---

## 10. Cloudflare AI boundary

The application calls Workers AI directly over its documented REST API. The
initial profiles are:

| Purpose | Initial model |
|---|---|
| Embeddings | `@cf/baai/bge-base-en-v1.5` (768 dimensions) |
| Reranking | `@cf/baai/bge-reranker-base` |
| Lab generation and tools | `@cf/zai-org/glm-4.7-flash` |

Model IDs are configuration values so a deprecation can be handled explicitly.
An embedding-model change is not a runtime fallback: it requires a full reindex.
A generation-model change affects only the learning harness.

The server-only Cloudflare client owns:

- Account and API-token authentication.
- Typed request/response validation.
- Embedding batches with bounded size.
- Request timeout and cancellation.
- Error classification, including quota, capacity, authentication, malformed
  response, and timeout.
- Model identifiers and embedding dimensions.
- Timing metadata without logging prompts or passages.

Cloudflare AI Gateway, automatic retries, provider fallback, and response
caching are not part of the initial design. Retrieval owns its deliberate
fallbacks so behavior stays visible while learning.

---

## 11. Index lifecycle

The index is rebuilt deliberately; no database trigger calls external services.

### Commands

Provide an operational command with four modes:

```text
pnpm search:index dry-run [lesson IDs]
pnpm search:index lessons <lesson IDs...>
pnpm search:index stale
pnpm search:index all
```

Dry-run parses and reports chunks without database or Cloudflare writes.
Selected and stale modes are the normal repair paths. Full rebuilding is
deliberate and reports the number of lessons, chunks, embeddings, lexical-only
rows, skips, and failures.

### Searchable live changes

Promotion and legacy import increment `search_revision` atomically with
replacing the live body. Changes to searchable live metadata (`title`,
`heading`, or `desc`) also increment it. This immediately invalidates old
search rows. Draft-body writes, discard, non-searchable metadata edits, access
changes, and unpublishing do not rebuild vectors. Publishing runs the selected
lesson through the stale/missing-index check so a newly published lesson becomes
searchable without rebuilding unchanged vectors unnecessarily.

Every path that increments `search_revision` calls a shared post-write index
coordinator. The content write itself remains authoritative: indexing is
attempted and its outcome is reported separately, but an inference failure does
not undo the content write. The MCP metadata tool and human CLIs must surface a
stale-index outcome and the exact repair command instead of returning an
unqualified success. Bulk import runs the coordinator after its database phase
and reports an aggregate indexing result.

After a successful live-body change:

1. Read and validate the current published body and revision.
2. Produce deterministic chunks and hashes.
3. Request embeddings in bounded batches.
4. If Cloudflare fails, retain the ability to install lexical-only rows with
   `embedding = null` and report the degraded outcome.
5. Atomically replace that lesson's derived rows.
6. Re-read the lesson revision before or during replacement; abort installation
   if it changed while inference was running.
7. Verify row counts, hashes, revision, and embedding profile.
8. Invalidate relevant search caches if any are introduced later.

Search indexing failure never rolls back a human-approved promotion. The
promotion/import command reports the separate indexing outcome and the exact
retry command. Until current-revision rows exist, the lesson is absent from
search rather than represented by stale text. Current lexical-only rows remain
searchable and semantic retrieval skips their null embeddings.

Access or status changes take effect immediately at query time because those
fields are not copied into the search table. Unpublishing therefore removes a
lesson without an index rewrite.

---

## 12. Learning projects

### Foundation — ingestion and evaluation baseline

Implement block extraction, structural chunking, anchors, schema, index command,
lexical search, and a first source-grounded evaluation set. Lexical retrieval is
the baseline against which semantic work is measured.

### Project 1 — semantic search

- Generate document embeddings in batches.
- Store and validate the active embedding profile.
- Embed submitted queries with the same profile.
- Compare exact cosine search with the pgvector ANN index.
- Expose vector-only evaluation and, after validation, the first semantic
  production path.

### Project 2 — hybrid search

- Run lexical and semantic retrieval independently.
- Fuse ranked candidates with Reciprocal Rank Fusion.
- Compare lexical-only, vector-only, and hybrid metrics.

### Project 3 — reranking

- Send only the bounded fused candidates to the Cloudflare reranker.
- Validate returned candidate indexes and scores.
- Compare hybrid versus hybrid-plus-reranker quality, latency, and quota use.

### Project 4 — RAG CLI

- Retrieve through the same access-safe service.
- Provide the best passages and identifiers to the configured LLM.
- Require passage citations in its output.
- Validate that every citation refers to supplied context.
- Mark uncited or unsupported output invalid; never publish it as course text.

### Project 5 — tool-calling CLI

Expose exactly three read-only tools:

```text
SearchCourse
GetLessonPassages
GetLessonMetadata
```

The harness validates every tool name and argument, supplies access scope from
the host rather than the model, and returns only readable published teaching
content. There is no generic SQL, filesystem, publishing, or mutation tool.

### Project 6 — bounded agent CLI

Allow the LLM to choose and invoke the three tools iteratively. The host owns
the loop, validation, access context, transcript, and a hard maximum of five
iterations. The model cannot change its access scope or termination limit.
Reaching the limit produces an incomplete result rather than another hidden
iteration.

All three CLI modes default to free-lesson access. Member/admin access requires
an explicit operator flag and still flows through the normal access model.

---

## 13. Failure and degradation behavior

| Failure | Public behavior | Operational behavior |
|---|---|---|
| Invalid/oversized query | Inline validation, no search | Validation event only |
| Embedding quota/capacity/timeout | Lexical results with restrained notice | Classified degradation and timings |
| Vector SQL failure | Lexical results | Error event; vector stage disabled for request |
| Reranker quota/capacity/timeout | Fused hybrid order | Classified degradation |
| Malformed reranker response | Fused hybrid order | Validation error, never partial unsafe reorder |
| Search database unavailable | Generic retry state | Server error without secrets or SQL in response |
| No readable lessons | Empty result | Do not query chunk content or call models |
| Stale revision/profile | Exclude stale rows | Surface in `search:index stale` report |
| Event-write failure | Search response remains successful | Server error log; telemetry is not a product gate |
| Lab model failure | Mark run incomplete | Non-zero CLI exit with stage and safe error category |

Fallback is one-way within a request. A failed probabilistic stage falls back
to the last complete deterministic ranking; it does not recursively retry or
silently switch embedding models.

---

## 14. Evaluation

The committed evaluation fixture contains no answer prose. Each case records:

```text
id
query
expected lesson ID
expected heading or block anchor
query category
source reference used for verification
```

Initial categories include conceptual paraphrases, exact ICT terms,
abbreviations, phrase searches, and queries whose correct result is absent from
a restricted access scope. Cases are drafted from published lessons and checked
against their `source_ref`; external trading knowledge is not used.

The evaluator runs the same corpus through:

- Lexical only.
- Vector only.
- Hybrid RRF.
- Hybrid plus reranker.

It reports Recall@5, Mean Reciprocal Rank, nDCG, latency by stage, provider
failures, and each query's ranked lesson/anchor results. The first reviewed run
establishes the baseline; no unsupported quality threshold is invented in the
design. Later changes must show their metric and per-query differences so a
headline average cannot hide a serious regression.

Evaluation that calls Cloudflare is explicit and never part of the default unit
suite. Reports are local artifacts unless a deliberately reviewed summary is
committed.

---

## 15. Verification strategy

### Unit tests

- Inline and block plain-text extraction.
- Structural chunk boundaries, headings, ranges, hashes, and deterministic IDs.
- Anchor generation and renderer output.
- Query normalization and 2–300 character validation.
- RRF, tie-breaking, reranker-response validation, lesson grouping, and limits.
- Safe lexical highlighting.
- Embedding-profile and search-revision rejection.
- HMAC user/query keys and secret-version behavior.
- Failure classification and fallback state transitions.

### Disposable database tests

- Migration constraints and indexes.
- Full-text ranking.
- Vector similarity and active-profile filtering.
- Query-time status/kind/search-revision joins.
- Readable-ID filtering before selecting content.
- Atomic replacement and concurrent search-revision refusal.
- Search-event insertion and retention deletion.

Use disposable PGlite where its vector extension covers the required operation;
otherwise keep the pgvector-specific check in an isolated, explicitly invoked
database test rather than silently weakening it. Do not run the repository's
real-database integration suite as routine verification.

### Component and end-to-end tests

- Desktop sidebar and mobile drawer submission.
- URL/query restoration and browser history.
- Initial, validation, empty, result, degraded, and failure states.
- One-result-per-lesson grouping and accessible additional-match disclosure.
- Exact-anchor navigation with real browser input.
- A distinctive inaccessible phrase never appears in response HTML, RSC data,
  result metadata, or telemetry.
- Anonymous, member, section-entitled, and admin-readable sets agree with
  `canRead()`.

### Safe baseline

Before completion of each production stage:

```text
pnpm test:unit
pnpm lint
pnpm build
```

Run targeted search browser tests after the build. Cloudflare and configured
real-database tests stay opt-in because they consume quota or affect external
infrastructure.

---

## 16. Observability and retention

One search trace records request-level metadata and stage spans:

```text
validation
access-set construction
query embedding
lexical retrieval
vector retrieval
RRF
reranking
lesson grouping
event write
```

The persisted event records request ID, pseudonymous user key, keyed query hash,
access class, model/profile IDs, candidate and result counts, returned lesson
IDs, timings, and degradation/error categories. It does not record user IDs,
emails, raw queries, passages, generated text, notes, IP addresses, or browser
fingerprints.

The event table is observability only. Failure to write telemetry cannot fail a
valid search, and no authorization or ranking decision reads from it. A
cron-secret-protected daily operation enforces the 30-day retention window.

The development CLI may print prompts, retrieved passages, tool calls, and model
responses to its invoking terminal for learning. It does not persist them by
default, and its output must not be committed because it can contain gated
course content.

---

## 17. Rollout and completion criteria

Each project is a separate review and deployment checkpoint. A later project is
not required to ship an earlier one.

The public search foundation is complete when:

- Sidebar and mobile explicit-submit search work.
- Only current, readable, published teaching-lesson chunks can be queried.
- Results group by lesson and link to exact rendered blocks.
- Stale revisions and profiles are excluded.
- Lexical fallback works without Cloudflare.
- Indexing, repair, evaluation, and retention commands report verifiable
  outcomes.
- Security and targeted E2E tests cover anonymous and entitled access.
- The safe baseline passes without new warnings.

The educational track is complete when the six project checkpoints each have a
working, measured implementation and the CLI RAG/tool/agent modes remain
read-only, access-scoped, citation-checked, bounded, and absent from public
routes.

---

## 18. External references

- [Cloudflare Workers AI overview](https://developers.cloudflare.com/workers-ai/)
- [Workers AI pricing and free allocation](https://developers.cloudflare.com/workers-ai/platform/pricing/)
- [BGE Base English embeddings](https://developers.cloudflare.com/workers-ai/models/bge-base-en-v1.5/)
- [BGE reranker](https://developers.cloudflare.com/workers-ai/models/bge-reranker-base/)
- [Workers AI function calling](https://developers.cloudflare.com/workers-ai/features/function-calling/)
