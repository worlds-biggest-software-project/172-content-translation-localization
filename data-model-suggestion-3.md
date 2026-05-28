# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Content Translation & Localization · Created: 2026-05-20

## Philosophy

This model uses a compact relational core for the entities that are queried constantly (projects, segments, translations) while delegating variable, domain-specific, and workflow-customizable data to JSONB columns. The result is a schema with fewer tables than a fully normalized model but more structure than a document database.

The insight driving this design is that a TMS platform must support enormous variation across organizations: different workflow stages, different QA rule sets, different file format metadata, different MT engine configurations, and different compliance requirements per jurisdiction. A fully normalized schema either forces all organizations through the same table structure (losing flexibility) or requires dozens of junction tables and nullable columns (losing clarity). JSONB columns absorb this variation cleanly -- the relational structure handles what's universal, and JSONB handles what's organization-specific.

This is the approach used by modern SaaS platforms that need rapid iteration. Lokalise and Crowdin both expose JSON-heavy APIs that suggest their internal models lean this way. The schema can be extended by adding keys to JSONB columns without database migrations, making it ideal for a platform shipping features quickly while maintaining data integrity on the core translation pipeline.

**Best for:** Rapid MVP development, multi-tenant SaaS where organizations have diverse configurations, and teams that want to iterate fast without frequent schema migrations.

**Trade-offs:**
- (+) Fewer tables (~18-22) with cleaner relationships
- (+) Flexible metadata: new fields added without migrations
- (+) JSONB columns can be indexed with GIN for efficient queries
- (+) Fast iteration: add a new workflow stage type or QA check without DDL
- (+) Natural fit for REST/GraphQL APIs that speak JSON natively
- (-) JSONB data lacks referential integrity enforcement
- (-) Complex JSONB queries can be harder to optimize than relational joins
- (-) JSONB schema validation must be enforced in application code or CHECK constraints
- (-) Reporting on JSONB fields requires extraction (->>, jsonb_path_query) rather than simple column access
- (-) Risk of JSONB columns becoming unstructured "junk drawers" without discipline

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| XLIFF 2.2 (ISO 21720) | Translation unit `metadata` JSONB stores XLIFF-specific attributes (inline codes, notes, change tracking); core fields are relational |
| TMX 1.4b | TM entries use relational source/target fields with JSONB `metadata` for TMX header properties (creation tool, segmentation type) |
| TBX v3 (ISO 30042) | Term entries store core fields relationally; TBX-specific attributes (subject field, administrative status) in JSONB |
| BCP 47 (RFC 5646) | `language` table with BCP 47 tags as primary identifier; JSONB `locale_data` carries CLDR overrides |
| Unicode CLDR | Plural rules and format data stored in language `locale_data` JSONB; app code consults this at runtime |
| ISO 17100:2015 | Workflow stages defined as JSONB arrays in `workflow_template.stages`; flexible enough to model any ISO 17100 process |
| ISO 18587:2017 | Post-editing metadata (PE type, edit distance) stored in translation `ai_data` JSONB |

---

## Core Schema

### Organization & Users

```sql
CREATE TABLE organization (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'free',
    settings        JSONB NOT NULL DEFAULT '{}',
    -- settings example:
    -- {
    --   "default_mt_engine": "deepl",
    --   "auto_approve_threshold": 0.95,
    --   "enforce_glossary": true,
    --   "allowed_file_formats": ["xliff", "json_i18next", "po", "android_xml"],
    --   "compliance": {"audit_retention_days": 2555, "require_reviewer_signoff": true}
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE app_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(320) NOT NULL UNIQUE,
    display_name    VARCHAR(255),
    avatar_url      TEXT,
    auth_provider   VARCHAR(50) NOT NULL DEFAULT 'email',
    profile         JSONB NOT NULL DEFAULT '{}',
    -- profile example:
    -- {
    --   "locale": "en-US",
    --   "expertise_domains": ["legal", "marketing"],
    --   "language_skills": [
    --     {"language": "en-US", "proficiency": "native"},
    --     {"language": "de-DE", "proficiency": "professional"}
    --   ]
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE org_member (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES app_user(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'translator',
    permissions     JSONB NOT NULL DEFAULT '[]',
    -- permissions example: ["project.create", "glossary.manage", "workflow.configure"]
    -- Overrides role defaults for fine-grained control
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organization_id, user_id)
);

CREATE INDEX idx_org_member_org ON org_member(organization_id);
CREATE INDEX idx_org_member_user ON org_member(user_id);
```

### Languages

```sql
CREATE TABLE language (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    bcp47_tag       VARCHAR(35) NOT NULL UNIQUE,
    english_name    VARCHAR(255) NOT NULL,
    native_name     VARCHAR(255),
    direction       VARCHAR(3) NOT NULL DEFAULT 'ltr',
    locale_data     JSONB NOT NULL DEFAULT '{}',
    -- locale_data example (derived from Unicode CLDR):
    -- {
    --   "plural_forms": 2,
    --   "plural_rule": "n != 1",
    --   "number_format": {"decimal": ",", "grouping": "."},
    --   "date_format": {"short": "dd.MM.yyyy", "long": "d. MMMM yyyy"},
    --   "script_code": "Latn"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_language_bcp47 ON language(bcp47_tag);
```

### Projects & Components

```sql
CREATE TABLE project (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL,
    description     TEXT,
    source_language_id UUID NOT NULL REFERENCES language(id),
    target_languages UUID[] NOT NULL DEFAULT '{}',  -- array of language IDs
    settings        JSONB NOT NULL DEFAULT '{}',
    -- settings example:
    -- {
    --   "workflow_template_id": "...",
    --   "mt_engines": ["deepl", "openai"],
    --   "glossary_ids": ["...", "..."],
    --   "tm_ids": ["...", "..."],
    --   "qa_rules": {
    --     "placeholder_check": true,
    --     "length_check": {"enabled": true, "max_expansion": 1.5},
    --     "glossary_enforcement": "strict",
    --     "ml_quality_threshold": 0.7
    --   },
    --   "auto_approve": {"enabled": true, "min_confidence": 0.95, "excluded_risk_levels": ["high", "critical"]},
    --   "vcs": {"provider": "github", "repo": "org/repo", "branch": "main", "auto_push": true}
    -- }
    is_archived     BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organization_id, slug)
);

CREATE INDEX idx_project_org ON project(organization_id);

CREATE TABLE component (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES project(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL,
    file_format     VARCHAR(50) NOT NULL,
    file_pattern    VARCHAR(500),
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- metadata example:
    -- {
    --   "repo_url": "https://github.com/org/repo",
    --   "branch": "main",
    --   "last_sync_commit": "abc123",
    --   "format_options": {"flatten_keys": true, "preserve_comments": true}
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(project_id, slug)
);

CREATE INDEX idx_component_project ON component(project_id);
```

### Translation Units & Translations

```sql
CREATE TABLE translation_unit (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    component_id    UUID NOT NULL REFERENCES component(id) ON DELETE CASCADE,
    key             VARCHAR(1000) NOT NULL,
    source_text     TEXT NOT NULL,
    source_hash     VARCHAR(64) NOT NULL,
    word_count      INTEGER NOT NULL DEFAULT 0,
    char_count      INTEGER NOT NULL DEFAULT 0,
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- metadata example:
    -- {
    --   "context": "Shown on the login page above the email field",
    --   "max_length": 50,
    --   "placeholders": [{"name": "username", "format": "string"}],
    --   "screenshot_url": "https://cdn.example.com/screenshots/login.png",
    --   "tags": ["ui", "auth", "critical"],
    --   "priority": "high",
    --   "xliff_notes": [{"from": "developer", "content": "Keep formal tone"}],
    --   "inline_codes": [{"id": "1", "type": "bold", "position": 12}]
    -- }
    is_hidden       BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(component_id, key)
);

CREATE INDEX idx_tu_component ON translation_unit(component_id);
CREATE INDEX idx_tu_source_hash ON translation_unit(source_hash);
CREATE INDEX idx_tu_metadata ON translation_unit USING gin(metadata jsonb_path_ops);

CREATE TABLE translation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    translation_unit_id UUID NOT NULL REFERENCES translation_unit(id) ON DELETE CASCADE,
    language_id     UUID NOT NULL REFERENCES language(id),
    target_text     TEXT,
    state           VARCHAR(20) NOT NULL DEFAULT 'untranslated',
    -- States: untranslated, machine_translated, translated, reviewed, approved, rejected

    -- Workflow tracking (relational for fast filtering)
    translator_id   UUID REFERENCES app_user(id),
    reviewer_id     UUID REFERENCES app_user(id),
    translated_at   TIMESTAMPTZ,
    reviewed_at     TIMESTAMPTZ,
    approved_at     TIMESTAMPTZ,

    -- AI and quality data (JSONB for flexibility)
    ai_data         JSONB NOT NULL DEFAULT '{}',
    -- ai_data example:
    -- {
    --   "mt_engine": "deepl",
    --   "mt_confidence": 0.92,
    --   "mt_output": "Willkommen bei unserer Plattform",
    --   "pe_type": "light",
    --   "edit_distance": 3,
    --   "risk_level": "low",
    --   "risk_factors": [],
    --   "qe_score": 0.88,
    --   "qe_model_version": "v2.1"
    -- }

    qa_results      JSONB NOT NULL DEFAULT '[]',
    -- qa_results example:
    -- [
    --   {"type": "glossary_violation", "severity": "warning", "message": "Expected 'API-Schlüssel' but found 'API Schlüssel'", "resolved": false},
    --   {"type": "placeholder_ok", "severity": "info", "message": "All placeholders present"}
    -- ]

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(translation_unit_id, language_id)
);

CREATE INDEX idx_translation_tu ON translation(translation_unit_id);
CREATE INDEX idx_translation_lang ON translation(language_id);
CREATE INDEX idx_translation_state ON translation(state);
CREATE INDEX idx_translation_ai ON translation USING gin(ai_data jsonb_path_ops);
CREATE INDEX idx_translation_qa ON translation USING gin(qa_results jsonb_path_ops);
```

### Translation Memory

```sql
CREATE TABLE translation_memory (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    source_language_id UUID NOT NULL REFERENCES language(id),
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- metadata example:
    -- {
    --   "domains": ["legal", "marketing"],
    --   "tmx_creation_tool": "content-tl-platform",
    --   "tmx_creation_tool_version": "1.0",
    --   "tmx_seg_type": "sentence"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_tm_org ON translation_memory(organization_id);

CREATE TABLE tm_entry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    translation_memory_id UUID NOT NULL REFERENCES translation_memory(id) ON DELETE CASCADE,
    source_text     TEXT NOT NULL,
    source_hash     VARCHAR(64) NOT NULL,
    target_text     TEXT NOT NULL,
    target_language_id UUID NOT NULL REFERENCES language(id),
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- metadata example:
    -- {
    --   "domain": "legal",
    --   "created_by": "user-uuid",
    --   "source_project": "project-uuid",
    --   "usage_count": 15,
    --   "last_used_at": "2026-04-10T14:30:00Z",
    --   "tmx_props": {"x-project": "website-v2", "x-context": "footer"}
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_tm_entry_memory ON tm_entry(translation_memory_id);
CREATE INDEX idx_tm_entry_hash ON tm_entry(source_hash, target_language_id);
CREATE INDEX idx_tm_entry_metadata ON tm_entry USING gin(metadata jsonb_path_ops);
```

### Glossary / Terminology

```sql
CREATE TABLE glossary (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    settings        JSONB NOT NULL DEFAULT '{}',
    -- settings example:
    -- {
    --   "domain": "legal",
    --   "enforcement": "strict",
    --   "case_sensitive": false,
    --   "tbx_dialect": "TBX-Basic"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_glossary_org ON glossary(organization_id);

CREATE TABLE glossary_term (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    glossary_id     UUID NOT NULL REFERENCES glossary(id) ON DELETE CASCADE,
    concept_id      VARCHAR(255),
    terms           JSONB NOT NULL,
    -- terms example (all languages for one concept in a single JSONB):
    -- {
    --   "en-US": {"term": "API key", "pos": "noun", "type": "preferred", "note": "Always two words, capitalized"},
    --   "de-DE": {"term": "API-Schlüssel", "pos": "noun", "type": "preferred"},
    --   "fr-FR": {"term": "clé API", "pos": "noun", "type": "preferred"},
    --   "ja-JP": {"term": "APIキー", "pos": "noun", "type": "preferred"}
    -- }
    definition      TEXT,
    subject_field   VARCHAR(255),
    is_deprecated   BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_glossary_term_glossary ON glossary_term(glossary_id);
CREATE INDEX idx_glossary_term_terms ON glossary_term USING gin(terms jsonb_path_ops);
```

### Workflow

```sql
CREATE TABLE workflow_template (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    stages          JSONB NOT NULL,
    -- stages example:
    -- [
    --   {"id": "mt", "name": "Machine Translate", "type": "auto", "config": {"engine": "best_available"}},
    --   {"id": "pe", "name": "Post-Edit", "type": "human", "role": "translator", "pe_type": "light"},
    --   {"id": "review", "name": "Review", "type": "human", "role": "reviewer", "required": true},
    --   {"id": "approve", "name": "Final Approval", "type": "human", "role": "manager", "required_for": ["legal", "marketing"]}
    -- ]
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_workflow_org ON workflow_template(organization_id);

-- Tracks current workflow position per translation
-- This is a relational table (not JSONB) because it's queried constantly for task assignment
CREATE TABLE workflow_task (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    translation_id  UUID NOT NULL REFERENCES translation(id) ON DELETE CASCADE,
    stage_id        VARCHAR(100) NOT NULL,  -- references stage.id in workflow_template.stages
    assignee_id     UUID REFERENCES app_user(id),
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    result          JSONB,
    -- result example: {"decision": "approved", "comment": "Good translation", "time_spent_seconds": 45}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    UNIQUE(translation_id, stage_id)
);

CREATE INDEX idx_wf_task_translation ON workflow_task(translation_id);
CREATE INDEX idx_wf_task_assignee ON workflow_task(assignee_id);
CREATE INDEX idx_wf_task_status ON workflow_task(status);
```

### Comments, Integrations & Audit

```sql
CREATE TABLE comment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    translation_unit_id UUID NOT NULL REFERENCES translation_unit(id) ON DELETE CASCADE,
    language_id     UUID REFERENCES language(id),
    author_id       UUID NOT NULL REFERENCES app_user(id),
    body            TEXT NOT NULL,
    parent_id       UUID REFERENCES comment(id),
    is_resolved     BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_comment_tu ON comment(translation_unit_id);

CREATE TABLE integration (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES project(id) ON DELETE CASCADE,
    type            VARCHAR(30) NOT NULL,  -- vcs, webhook, figma, slack, cms
    config          JSONB NOT NULL,
    -- VCS example:
    -- {"provider": "github", "repo": "org/repo", "branch": "main", "auto_push": true, "credentials_ref": "vault://github/token-123"}
    -- Webhook example:
    -- {"url": "https://hooks.example.com/tl", "events": ["translation.approved", "import.completed"], "secret": "..."}
    -- Figma example:
    -- {"file_key": "abc123", "auto_sync": true, "credentials_ref": "vault://figma/token-456"}
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_synced_at  TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_integration_project ON integration(project_id);
CREATE INDEX idx_integration_type ON integration(type);

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    actor_id        UUID REFERENCES app_user(id),
    action          VARCHAR(100) NOT NULL,
    resource_type   VARCHAR(50) NOT NULL,
    resource_id     UUID NOT NULL,
    changes         JSONB,
    -- changes example:
    -- {"target_text": {"old": "Bienvenue", "new": "Bienvenue !"}, "state": {"old": "translated", "new": "reviewed"}}
    context         JSONB,
    -- context example: {"ip": "192.168.1.1", "user_agent": "...", "correlation_id": "..."}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_org ON audit_log(organization_id);
CREATE INDEX idx_audit_resource ON audit_log(resource_type, resource_id);
CREATE INDEX idx_audit_action ON audit_log(action);
CREATE INDEX idx_audit_created ON audit_log(created_at);
```

## Example Queries

### Find all translations with low MT confidence that need human review

```sql
SELECT tu.key, t.target_text, t.ai_data->>'mt_engine' AS engine,
       (t.ai_data->>'mt_confidence')::real AS confidence,
       l.bcp47_tag AS language
FROM translation t
JOIN translation_unit tu ON t.translation_unit_id = tu.id
JOIN language l ON t.language_id = l.id
WHERE t.state = 'machine_translated'
  AND (t.ai_data->>'mt_confidence')::real < 0.7
ORDER BY confidence ASC;
```

### Find all unresolved QA issues across a project

```sql
SELECT tu.key, l.bcp47_tag AS language,
       issue->>'type' AS check_type,
       issue->>'severity' AS severity,
       issue->>'message' AS message
FROM translation t
JOIN translation_unit tu ON t.translation_unit_id = tu.id
JOIN component c ON tu.component_id = c.id
JOIN language l ON t.language_id = l.id,
LATERAL jsonb_array_elements(t.qa_results) AS issue
WHERE c.project_id = :project_id
  AND (issue->>'resolved')::boolean IS NOT TRUE
  AND issue->>'severity' IN ('warning', 'error', 'critical')
ORDER BY
    CASE issue->>'severity'
        WHEN 'critical' THEN 1 WHEN 'error' THEN 2 WHEN 'warning' THEN 3
    END;
```

### Look up a glossary term across all languages

```sql
SELECT gt.concept_id, gt.definition,
       lang_key AS language,
       lang_value->>'term' AS term,
       lang_value->>'type' AS term_type
FROM glossary_term gt,
LATERAL jsonb_each(gt.terms) AS t(lang_key, lang_value)
WHERE gt.glossary_id = :glossary_id
  AND lang_value->>'term' ILIKE '%API%';
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organization & Users | 3 | org, users, members |
| Languages | 1 | BCP 47 with CLDR JSONB |
| Projects & Components | 2 | project settings in JSONB |
| Translation Units | 2 | units with metadata JSONB, translations with ai_data/qa JSONB |
| Translation Memory | 2 | TM with TMX metadata JSONB |
| Glossary | 2 | multi-language terms in single JSONB column |
| Workflow | 2 | templates as JSONB stages, tasks relational |
| Comments | 1 | threaded comments |
| Integrations | 1 | unified integration table with type-specific JSONB config |
| Audit | 1 | changes and context in JSONB |
| **Total** | **17** | |

---

## Key Design Decisions

1. **Glossary terms stored as a single JSONB per concept** rather than one row per language. This mirrors how translators work -- they look up a concept and see all language variants at once. The trade-off is that querying "all French terms" requires JSONB extraction, but GIN indexes make this efficient.

2. **QA results embedded in the translation row** as a JSONB array. QA checks run frequently and results are always consumed alongside the translation. Storing them in the same row eliminates a JOIN and keeps the data co-located for cache efficiency.

3. **AI/MT data in `ai_data` JSONB** rather than dedicated columns because MT engines, quality estimation models, and risk classifiers evolve rapidly. New AI features (cultural adaptation scores, terminology gap analysis) can be added as new JSONB keys without schema changes.

4. **Unified `integration` table** with type-specific JSONB config replaces separate tables for webhooks, VCS, Figma, Slack, etc. New integration types can be added without DDL. The `type` column enables type-safe querying.

5. **`target_languages` as a UUID array** on the project table avoids a junction table for the common "list project languages" query. PostgreSQL array operators (`@>`, `&&`) support efficient membership and overlap checks.

6. **Workflow templates define stages as JSONB arrays** allowing organizations to create arbitrarily complex approval chains without schema changes. The `workflow_task` table is relational because task assignment and status filtering must be fast.

7. **User permissions as JSONB arrays** on `org_member` provide fine-grained override capability on top of role-based defaults. This avoids a separate permissions table while still supporting permission checks like `permissions @> '["glossary.manage"]'`.

8. **Single `audit_log` table with JSONB `changes`** captures before/after diffs for any field type. This is simpler than typed audit tables and handles JSONB field changes naturally (the diff itself is JSONB).
