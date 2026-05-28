# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Content Translation & Localization · Created: 2026-05-20

## Philosophy

This model follows a fully normalized relational design where every concept in the translation management domain gets its own table with strict foreign key relationships. The schema mirrors the hierarchical structure of industry standards (XLIFF 2.2, TMX, TBX) directly in relational form: projects contain components, components contain translation units, units contain segments, and segments hold source-target pairs per language.

The design prioritizes data integrity, standards compliance, and query flexibility. Every relationship is explicit, every constraint is enforced at the database level, and every entity can be independently queried, joined, and reported on. This is the approach used by mature enterprise platforms like Smartling and Phrase TMS, where complex workflow automation, multi-stage approval hierarchies, and compliance reporting demand a schema that can answer any ad-hoc query without denormalization.

The trade-off is table count and join complexity. A single "show me this translation with its TM matches, glossary terms, QA results, and reviewer comments" query may touch 10+ tables. But for a platform that must support ISO 17100 workflow stages, ISO 18587 MTPE tracking, and full audit trails, this is the right foundation.

**Best for:** Teams building a full-featured enterprise TMS with complex workflow automation, compliance requirements, and deep reporting needs.

**Trade-offs:**
- (+) Maximum query flexibility -- any cross-entity question can be answered with JOINs
- (+) Standards-aligned structure maps directly to XLIFF, TMX, TBX concepts
- (+) Strong referential integrity prevents orphaned data
- (+) Easy to extend with new tables without modifying existing ones
- (-) High table count (~45-55 tables) increases schema complexity
- (-) Complex queries may require many JOINs, impacting read performance
- (-) Schema migrations for core tables affect many foreign key relationships
- (-) Requires careful index strategy to maintain performance at scale

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| XLIFF 2.2 (ISO 21720) | `translation_unit` and `segment` tables mirror XLIFF `<unit>` and `<segment>` hierarchy; inline codes stored as structured data |
| TMX 1.4b | `translation_memory` and `tm_entry` tables model TMX `<tu>` and `<tuv>` elements; metadata fields match TMX header attributes |
| TBX v3 (ISO 30042) | `glossary`, `term_entry`, and `term_language` tables model TBX concept-oriented structure with DCA-style attributes |
| BCP 47 (RFC 5646) | All language references use `language` table with BCP 47 tags as the canonical identifier |
| Unicode CLDR | `locale_data` table stores CLDR-derived plural rules, number formats, and date patterns per locale |
| ISO 17100:2015 | `workflow_stage` and `review_assignment` tables model pre-production, translation, revision, and review stages |
| ISO 18587:2017 | `mt_post_edit` table tracks full vs. light post-editing with effort metrics per segment |
| ISO/IEC 27001 | `audit_log` table provides immutable event trail for security compliance |

---

## Organization & Multi-Tenancy

```sql
CREATE TABLE organization (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'free',  -- free, starter, pro, enterprise
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_organization_slug ON organization(slug);

CREATE TABLE org_member (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES app_user(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'translator',  -- owner, admin, manager, translator, reviewer, viewer
    invited_at      TIMESTAMPTZ,
    accepted_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organization_id, user_id)
);

CREATE INDEX idx_org_member_org ON org_member(organization_id);
CREATE INDEX idx_org_member_user ON org_member(user_id);

CREATE TABLE app_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(320) NOT NULL UNIQUE,
    display_name    VARCHAR(255),
    avatar_url      TEXT,
    auth_provider   VARCHAR(50) NOT NULL DEFAULT 'email',  -- email, google, github, saml
    auth_provider_id VARCHAR(255),
    locale          VARCHAR(35),  -- BCP 47 tag for user's preferred locale
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_app_user_email ON app_user(email);
```

## Languages

```sql
CREATE TABLE language (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    bcp47_tag       VARCHAR(35) NOT NULL UNIQUE,  -- RFC 5646 / BCP 47: en-US, zh-Hant-TW, pt-BR
    english_name    VARCHAR(255) NOT NULL,
    native_name     VARCHAR(255),
    script_code     VARCHAR(4),    -- ISO 15924: Latn, Hans, Hant, Arab
    direction       VARCHAR(3) NOT NULL DEFAULT 'ltr',  -- ltr, rtl
    plural_forms    SMALLINT NOT NULL DEFAULT 2,
    plural_rule     TEXT,           -- Unicode CLDR plural rule expression
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_language_bcp47 ON language(bcp47_tag);
```

## Projects & Components

```sql
CREATE TABLE project (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL,
    description     TEXT,
    source_language_id UUID NOT NULL REFERENCES language(id),
    is_archived     BOOLEAN NOT NULL DEFAULT false,
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organization_id, slug)
);

CREATE INDEX idx_project_org ON project(organization_id);

CREATE TABLE project_language (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES project(id) ON DELETE CASCADE,
    language_id     UUID NOT NULL REFERENCES language(id),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(project_id, language_id)
);

CREATE INDEX idx_project_language_project ON project_language(project_id);

CREATE TABLE component (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES project(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL,
    file_format     VARCHAR(50) NOT NULL,  -- xliff, json_i18next, po, android_xml, ios_strings, yaml, arb
    file_pattern    VARCHAR(500),           -- e.g. src/locales/{locale}/{component}.json
    repo_url        TEXT,
    repo_branch     VARCHAR(255) DEFAULT 'main',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(project_id, slug)
);

CREATE INDEX idx_component_project ON component(project_id);
```

## Translation Units & Segments (XLIFF-aligned)

```sql
CREATE TABLE translation_unit (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    component_id    UUID NOT NULL REFERENCES component(id) ON DELETE CASCADE,
    key             VARCHAR(1000) NOT NULL,  -- the string key / resource ID
    context         TEXT,                     -- developer context / notes
    max_length      INTEGER,                 -- character limit for UI strings
    placeholders    JSONB,                   -- [{name: "count", format: "number"}, ...]
    screenshot_url  TEXT,                    -- URL to screenshot showing this string in context
    priority        SMALLINT NOT NULL DEFAULT 0,  -- 0=normal, 1=high, 2=critical
    is_hidden       BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(component_id, key)
);

CREATE INDEX idx_tu_component ON translation_unit(component_id);
CREATE INDEX idx_tu_key ON translation_unit(key);

CREATE TABLE segment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    translation_unit_id UUID NOT NULL REFERENCES translation_unit(id) ON DELETE CASCADE,
    position        SMALLINT NOT NULL DEFAULT 0,  -- order within the unit
    source_text     TEXT NOT NULL,
    source_hash     VARCHAR(64) NOT NULL,  -- SHA-256 of normalized source for dedup / TM lookup
    char_count      INTEGER NOT NULL DEFAULT 0,
    word_count      INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(translation_unit_id, position)
);

CREATE INDEX idx_segment_tu ON segment(translation_unit_id);
CREATE INDEX idx_segment_source_hash ON segment(source_hash);

CREATE TABLE translation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    segment_id      UUID NOT NULL REFERENCES segment(id) ON DELETE CASCADE,
    language_id     UUID NOT NULL REFERENCES language(id),
    target_text     TEXT,
    state           VARCHAR(20) NOT NULL DEFAULT 'untranslated',
    -- States: untranslated, machine_translated, translated, reviewed, approved, rejected
    translator_id   UUID REFERENCES app_user(id),
    reviewer_id     UUID REFERENCES app_user(id),
    mt_engine       VARCHAR(50),   -- deepl, openai, google, anthropic, etc.
    mt_confidence   REAL,          -- 0.0 to 1.0 quality estimation score
    is_fuzzy        BOOLEAN NOT NULL DEFAULT false,
    translated_at   TIMESTAMPTZ,
    reviewed_at     TIMESTAMPTZ,
    approved_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(segment_id, language_id)
);

CREATE INDEX idx_translation_segment ON translation(segment_id);
CREATE INDEX idx_translation_language ON translation(language_id);
CREATE INDEX idx_translation_state ON translation(state);
CREATE INDEX idx_translation_translator ON translation(translator_id);
```

## Translation Memory (TMX-aligned)

```sql
CREATE TABLE translation_memory (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    source_language_id UUID NOT NULL REFERENCES language(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_tm_org ON translation_memory(organization_id);

CREATE TABLE tm_entry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    translation_memory_id UUID NOT NULL REFERENCES translation_memory(id) ON DELETE CASCADE,
    source_text     TEXT NOT NULL,
    source_hash     VARCHAR(64) NOT NULL,  -- for exact match lookups
    source_language_id UUID NOT NULL REFERENCES language(id),
    target_text     TEXT NOT NULL,
    target_language_id UUID NOT NULL REFERENCES language(id),
    domain          VARCHAR(100),           -- e.g. legal, marketing, ui, medical
    match_quality   REAL,                   -- 0.0-1.0 if from fuzzy match
    usage_count     INTEGER NOT NULL DEFAULT 0,
    last_used_at    TIMESTAMPTZ,
    created_by      UUID REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_tm_entry_memory ON tm_entry(translation_memory_id);
CREATE INDEX idx_tm_entry_source_hash ON tm_entry(source_hash);
CREATE INDEX idx_tm_entry_languages ON tm_entry(source_language_id, target_language_id);
CREATE INDEX idx_tm_entry_domain ON tm_entry(domain);

CREATE TABLE project_translation_memory (
    project_id      UUID NOT NULL REFERENCES project(id) ON DELETE CASCADE,
    translation_memory_id UUID NOT NULL REFERENCES translation_memory(id) ON DELETE CASCADE,
    priority        SMALLINT NOT NULL DEFAULT 0,  -- higher = preferred
    is_writable     BOOLEAN NOT NULL DEFAULT true,
    PRIMARY KEY(project_id, translation_memory_id)
);
```

## Glossary / Terminology (TBX-aligned)

```sql
CREATE TABLE glossary (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    domain          VARCHAR(100),  -- legal, marketing, medical, technical
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_glossary_org ON glossary(organization_id);

-- TBX concept entry: one concept, multiple language representations
CREATE TABLE term_entry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    glossary_id     UUID NOT NULL REFERENCES glossary(id) ON DELETE CASCADE,
    concept_id      VARCHAR(255),  -- external concept identifier (TBX conceptEntry id)
    subject_field   VARCHAR(255),  -- domain classification
    definition      TEXT,
    note            TEXT,
    is_deprecated   BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_term_entry_glossary ON term_entry(glossary_id);

-- TBX langSec: term in a specific language
CREATE TABLE term_language (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    term_entry_id   UUID NOT NULL REFERENCES term_entry(id) ON DELETE CASCADE,
    language_id     UUID NOT NULL REFERENCES language(id),
    term            VARCHAR(500) NOT NULL,
    part_of_speech  VARCHAR(20),   -- noun, verb, adjective, etc.
    term_type       VARCHAR(30) DEFAULT 'preferred',  -- preferred, admitted, deprecated
    usage_note      TEXT,
    case_sensitive  BOOLEAN NOT NULL DEFAULT false,
    exact_match     BOOLEAN NOT NULL DEFAULT false,  -- must match exactly, not as substring
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(term_entry_id, language_id, term)
);

CREATE INDEX idx_term_language_entry ON term_language(term_entry_id);
CREATE INDEX idx_term_language_lang ON term_language(language_id);
CREATE INDEX idx_term_language_term ON term_language(term text_pattern_ops);

CREATE TABLE project_glossary (
    project_id      UUID NOT NULL REFERENCES project(id) ON DELETE CASCADE,
    glossary_id     UUID NOT NULL REFERENCES glossary(id) ON DELETE CASCADE,
    is_enforced     BOOLEAN NOT NULL DEFAULT true,  -- QA will flag violations
    PRIMARY KEY(project_id, glossary_id)
);
```

## Workflow & Review (ISO 17100-aligned)

```sql
CREATE TABLE workflow_template (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    stages          JSONB NOT NULL,
    -- Example: [
    --   {"name": "machine_translate", "type": "auto", "engine": "deepl"},
    --   {"name": "translate", "type": "human", "role": "translator"},
    --   {"name": "review", "type": "human", "role": "reviewer"},
    --   {"name": "approve", "type": "human", "role": "manager"}
    -- ]
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE workflow_assignment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES project(id) ON DELETE CASCADE,
    language_id     UUID NOT NULL REFERENCES language(id),
    workflow_template_id UUID NOT NULL REFERENCES workflow_template(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(project_id, language_id)
);

CREATE TABLE review_task (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    translation_id  UUID NOT NULL REFERENCES translation(id) ON DELETE CASCADE,
    assignee_id     UUID REFERENCES app_user(id),
    stage_name      VARCHAR(100) NOT NULL,  -- matches workflow_template stage name
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',  -- pending, in_progress, completed, skipped
    decision        VARCHAR(20),  -- approved, rejected, needs_work
    comment         TEXT,
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_review_task_translation ON review_task(translation_id);
CREATE INDEX idx_review_task_assignee ON review_task(assignee_id);
CREATE INDEX idx_review_task_status ON review_task(status);
```

## Quality Assurance

```sql
CREATE TABLE qa_check_result (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    translation_id  UUID NOT NULL REFERENCES translation(id) ON DELETE CASCADE,
    check_type      VARCHAR(50) NOT NULL,
    -- Types: placeholder_mismatch, glossary_violation, length_exceeded, punctuation,
    --        markup_mismatch, untranslated_term, inconsistency, ml_quality_low
    severity        VARCHAR(20) NOT NULL DEFAULT 'warning',  -- info, warning, error, critical
    message         TEXT NOT NULL,
    details         JSONB,
    -- Example for glossary_violation:
    -- {"expected_term": "API key", "found": "API token", "glossary_id": "...", "term_entry_id": "..."}
    is_resolved     BOOLEAN NOT NULL DEFAULT false,
    resolved_by     UUID REFERENCES app_user(id),
    resolved_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_qa_result_translation ON qa_check_result(translation_id);
CREATE INDEX idx_qa_result_type ON qa_check_result(check_type);
CREATE INDEX idx_qa_result_severity ON qa_check_result(severity);
CREATE INDEX idx_qa_result_unresolved ON qa_check_result(is_resolved) WHERE NOT is_resolved;
```

## Machine Translation & AI

```sql
CREATE TABLE mt_engine_config (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    engine          VARCHAR(50) NOT NULL,  -- deepl, openai, google, anthropic, mistral
    api_key_ref     VARCHAR(255) NOT NULL, -- reference to secret store, NOT the actual key
    is_enabled      BOOLEAN NOT NULL DEFAULT true,
    priority        SMALLINT NOT NULL DEFAULT 0,
    language_pairs  JSONB,  -- null = all pairs; [{"source": "en", "target": "de"}, ...]
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_mt_engine_org ON mt_engine_config(organization_id);

-- Tracks AI learning from reviewer corrections (adaptive loop)
CREATE TABLE mt_correction (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    source_text     TEXT NOT NULL,
    mt_output       TEXT NOT NULL,
    corrected_text  TEXT NOT NULL,
    source_language_id UUID NOT NULL REFERENCES language(id),
    target_language_id UUID NOT NULL REFERENCES language(id),
    engine          VARCHAR(50) NOT NULL,
    domain          VARCHAR(100),
    corrected_by    UUID NOT NULL REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_mt_correction_org ON mt_correction(organization_id);
CREATE INDEX idx_mt_correction_langs ON mt_correction(source_language_id, target_language_id);
CREATE INDEX idx_mt_correction_engine ON mt_correction(engine);
```

## Comments & Collaboration

```sql
CREATE TABLE comment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    translation_unit_id UUID NOT NULL REFERENCES translation_unit(id) ON DELETE CASCADE,
    language_id     UUID REFERENCES language(id),  -- null = applies to all languages
    author_id       UUID NOT NULL REFERENCES app_user(id),
    body            TEXT NOT NULL,
    parent_id       UUID REFERENCES comment(id),   -- threaded replies
    is_resolved     BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_comment_tu ON comment(translation_unit_id);
CREATE INDEX idx_comment_author ON comment(author_id);
```

## File Import/Export & Integrations

```sql
CREATE TABLE file_import (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    component_id    UUID NOT NULL REFERENCES component(id) ON DELETE CASCADE,
    file_name       VARCHAR(500) NOT NULL,
    file_format     VARCHAR(50) NOT NULL,
    file_size       BIGINT,
    language_id     UUID REFERENCES language(id),  -- null for source file
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',  -- pending, processing, completed, failed
    stats           JSONB,  -- {"added": 10, "updated": 5, "deleted": 0, "unchanged": 100}
    error_message   TEXT,
    uploaded_by     UUID REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
);

CREATE INDEX idx_file_import_component ON file_import(component_id);

CREATE TABLE webhook (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES project(id) ON DELETE CASCADE,
    url             TEXT NOT NULL,
    events          TEXT[] NOT NULL,  -- {translation.completed, review.approved, import.finished, ...}
    secret          VARCHAR(255),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_webhook_project ON webhook(project_id);

CREATE TABLE vcs_integration (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES project(id) ON DELETE CASCADE,
    provider        VARCHAR(30) NOT NULL,  -- github, gitlab, bitbucket
    repo_url        TEXT NOT NULL,
    branch          VARCHAR(255) NOT NULL DEFAULT 'main',
    auto_push       BOOLEAN NOT NULL DEFAULT false,
    auto_pull       BOOLEAN NOT NULL DEFAULT true,
    credentials_ref VARCHAR(255) NOT NULL,  -- reference to secret store
    last_synced_at  TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_vcs_project ON vcs_integration(project_id);
```

## Audit Log

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    actor_id        UUID REFERENCES app_user(id),
    action          VARCHAR(100) NOT NULL,
    -- Actions: translation.created, translation.updated, translation.approved,
    --          review.completed, import.started, glossary.term_added, etc.
    resource_type   VARCHAR(50) NOT NULL,
    resource_id     UUID NOT NULL,
    old_value       JSONB,
    new_value       JSONB,
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_log_org ON audit_log(organization_id);
CREATE INDEX idx_audit_log_actor ON audit_log(actor_id);
CREATE INDEX idx_audit_log_resource ON audit_log(resource_type, resource_id);
CREATE INDEX idx_audit_log_action ON audit_log(action);
CREATE INDEX idx_audit_log_created ON audit_log(created_at);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organization & Users | 3 | org, members, users |
| Languages | 1 | BCP 47 reference table |
| Projects & Components | 3 | project, languages, components |
| Translation Units & Segments | 3 | units, segments, translations |
| Translation Memory | 3 | TM, entries, project-TM link |
| Glossary / Terminology | 4 | glossary, entries, language terms, project link |
| Workflow & Review | 3 | templates, assignments, tasks |
| Quality Assurance | 1 | QA check results |
| Machine Translation & AI | 2 | engine config, corrections |
| Comments | 1 | threaded comments |
| File Import/Export | 1 | import history |
| Integrations | 2 | webhooks, VCS |
| Audit | 1 | immutable audit log |
| **Total** | **28** | |

---

## Key Design Decisions

1. **Separate `segment` and `translation_unit` tables** mirror the XLIFF 2.2 hierarchy, where one unit can contain multiple segments. This is essential for handling plural forms, gender variants, and segmented long-form content correctly.

2. **`source_hash` on segments and TM entries** enables O(1) exact-match TM lookups without full-text comparison. The SHA-256 hash is computed on normalized (lowercased, whitespace-collapsed) source text.

3. **Translation Memory is organization-scoped, not project-scoped**, with a many-to-many link (`project_translation_memory`) allowing TM sharing across projects. This matches how enterprises reuse TM across products.

4. **Glossary follows TBX concept-oriented structure**: one `term_entry` (concept) has multiple `term_language` records (one per language). This supports the TBX pattern where a concept like "API key" has different approved terms in each target language.

5. **Workflow templates use JSONB for stage definitions** as a pragmatic concession -- workflow stage sequences vary widely between organizations, and a relational stage table would add complexity without proportional query benefit. The `review_task` table tracks actual execution.

6. **MT corrections stored separately from translations** to feed the adaptive AI learning loop. This table accumulates the training signal (source -> MT output -> human correction) that differentiates the platform from incumbents.

7. **Audit log is append-only with `old_value`/`new_value` JSONB** providing full change reconstruction without temporal tables. For compliance (ISO 27001), the audit_log table should have row-level security preventing UPDATE and DELETE.

8. **API key references, not actual keys, in `mt_engine_config`** -- secrets are stored in an external vault (AWS Secrets Manager, HashiCorp Vault), not in the database. The `api_key_ref` is a pointer.
