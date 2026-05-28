# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: Content Translation & Localization · Created: 2026-05-20

## Philosophy

This model combines a relational core for operational CRUD (projects, translations, users) with a property graph layer for relationship-intensive queries that are awkward or slow in pure relational schemas. The graph layer models the web of connections between translations, translators, terminology, quality signals, and content dependencies -- enabling queries like "find all translations that use a deprecated glossary term, trace them back to the translator who introduced the term, and find all other translations by that translator that may have the same issue."

Translation management is inherently relationship-heavy. A single translation connects to: its source segment, the component it belongs to, the project, the organization, the translator who worked on it, the reviewer who approved it, the MT engine that generated the first draft, the TM entries that influenced it, the glossary terms it must honour, the QA checks it triggered, and the file import that created it. In a normalized relational model, answering multi-hop questions across these relationships requires complex multi-JOIN queries. In a graph, they become simple traversals.

The graph layer is implemented using PostgreSQL's `ltree` extension for hierarchical paths and a flexible edge table for non-hierarchical relationships. This avoids introducing a separate graph database (Neo4j, Neptune) while providing graph-like query capabilities. For teams that outgrow this, the edge table maps cleanly to a dedicated graph database.

**Best for:** Platforms where relationship analysis is a core value proposition -- cross-project terminology harmonization, translator skill profiling, content dependency mapping, conflict-of-interest detection, and AI-powered translation routing.

**Trade-offs:**
- (+) Multi-hop relationship queries are natural and fast (no N-way JOINs)
- (+) Cross-project terminology harmonization becomes a graph traversal
- (+) Translator-term-domain expertise can be inferred from graph structure
- (+) Content dependency tracking (segment A references segment B) is first-class
- (+) Graph can power AI features: skill matching, risk propagation, impact analysis
- (-) Dual-model complexity: developers must understand both relational and graph paradigms
- (-) Edge table can grow large if not managed (periodic cleanup needed)
- (-) Graph queries via SQL CTEs are less intuitive than Cypher or Gremlin
- (-) Requires the `ltree` and `btree_gin` PostgreSQL extensions
- (-) Consistency between relational tables and graph edges must be maintained in application code

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| XLIFF 2.2 (ISO 21720) | Core translation tables are XLIFF-aligned; graph edges model XLIFF cross-references between units |
| TMX 1.4b | TM entries are relational; graph edges connect TM entries to their source translations for provenance |
| TBX v3 (ISO 30042) | Glossary terms are relational; graph connects terms to translations that use them, enabling cascade impact analysis |
| BCP 47 (RFC 5646) | Language nodes in the graph enable language-pair traversals for MT engine routing |
| ISO 17100:2015 | Workflow stages modeled as graph paths: Translation -> Review -> Approval with edge metadata |
| ISO 18587:2017 | Post-editing relationships tracked as edges: MT_OUTPUT -> POST_EDIT -> APPROVED with effort metadata |
| Unicode CLDR | CLDR locale hierarchy modeled as ltree paths (e.g., `und.Latn.en.US`) for locale fallback traversal |

---

## Graph Layer

```sql
-- Required extensions
CREATE EXTENSION IF NOT EXISTS ltree;
CREATE EXTENSION IF NOT EXISTS btree_gin;

-- Graph node: every entity that participates in relationships gets a node
CREATE TABLE graph_node (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    node_type       VARCHAR(50) NOT NULL,
    -- Node types: organization, project, component, translation_unit, translation,
    --             user, glossary, term, tm_entry, language, mt_engine, file_import
    entity_id       UUID NOT NULL,          -- FK to the actual entity table
    label           VARCHAR(500),           -- human-readable label for visualization
    path            ltree,                  -- hierarchical path: org.project.component.unit
    properties      JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(node_type, entity_id)
);

CREATE INDEX idx_gn_type ON graph_node(node_type);
CREATE INDEX idx_gn_entity ON graph_node(entity_id);
CREATE INDEX idx_gn_path ON graph_node USING gist(path);
CREATE INDEX idx_gn_properties ON graph_node USING gin(properties jsonb_path_ops);

-- Graph edge: typed, directed relationships between nodes
CREATE TABLE graph_edge (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_node_id  UUID NOT NULL REFERENCES graph_node(id) ON DELETE CASCADE,
    target_node_id  UUID NOT NULL REFERENCES graph_node(id) ON DELETE CASCADE,
    edge_type       VARCHAR(100) NOT NULL,
    -- Edge types:
    --   BELONGS_TO          (component -> project, project -> organization)
    --   TRANSLATED_BY       (translation -> user)
    --   REVIEWED_BY         (translation -> user)
    --   USES_TERM           (translation -> glossary_term)
    --   VIOLATES_TERM       (translation -> glossary_term, with severity)
    --   GENERATED_BY        (translation -> mt_engine)
    --   MATCHED_FROM_TM     (translation -> tm_entry, with match %)
    --   DEPENDS_ON          (translation_unit -> translation_unit, content references)
    --   EXPERT_IN           (user -> language, with proficiency)
    --   SPECIALIZES_IN      (user -> domain, inferred from corrections)
    --   CORRECTED           (user -> translation, with edit distance)
    --   IMPORTED_FROM       (translation_unit -> file_import)
    --   TARGETS_LANGUAGE     (project -> language)
    weight          REAL DEFAULT 1.0,       -- edge strength (match %, confidence, proficiency)
    properties      JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ge_source ON graph_edge(source_node_id);
CREATE INDEX idx_ge_target ON graph_edge(target_node_id);
CREATE INDEX idx_ge_type ON graph_edge(edge_type);
CREATE INDEX idx_ge_source_type ON graph_edge(source_node_id, edge_type);
CREATE INDEX idx_ge_target_type ON graph_edge(target_node_id, edge_type);
CREATE INDEX idx_ge_properties ON graph_edge USING gin(properties jsonb_path_ops);
```

## Relational Core

### Organization, Users, Languages

```sql
CREATE TABLE organization (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'free',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE app_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(320) NOT NULL UNIQUE,
    display_name    VARCHAR(255),
    auth_provider   VARCHAR(50) NOT NULL DEFAULT 'email',
    locale          VARCHAR(35),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE org_member (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES app_user(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'translator',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organization_id, user_id)
);

CREATE INDEX idx_org_member_org ON org_member(organization_id);
CREATE INDEX idx_org_member_user ON org_member(user_id);

CREATE TABLE language (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    bcp47_tag       VARCHAR(35) NOT NULL UNIQUE,
    english_name    VARCHAR(255) NOT NULL,
    native_name     VARCHAR(255),
    direction       VARCHAR(3) NOT NULL DEFAULT 'ltr',
    plural_forms    SMALLINT NOT NULL DEFAULT 2,
    locale_path     ltree,  -- CLDR hierarchy: und.Latn.en.US for locale fallback
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_language_bcp47 ON language(bcp47_tag);
CREATE INDEX idx_language_path ON language USING gist(locale_path);
```

### Projects, Components, Translation Units

```sql
CREATE TABLE project (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL,
    source_language_id UUID NOT NULL REFERENCES language(id),
    settings        JSONB NOT NULL DEFAULT '{}',
    is_archived     BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organization_id, slug)
);

CREATE INDEX idx_project_org ON project(organization_id);

CREATE TABLE project_language (
    project_id      UUID NOT NULL REFERENCES project(id) ON DELETE CASCADE,
    language_id     UUID NOT NULL REFERENCES language(id),
    PRIMARY KEY(project_id, language_id)
);

CREATE TABLE component (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES project(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL,
    file_format     VARCHAR(50) NOT NULL,
    file_pattern    VARCHAR(500),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(project_id, slug)
);

CREATE INDEX idx_component_project ON component(project_id);

CREATE TABLE translation_unit (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    component_id    UUID NOT NULL REFERENCES component(id) ON DELETE CASCADE,
    key             VARCHAR(1000) NOT NULL,
    source_text     TEXT NOT NULL,
    source_hash     VARCHAR(64) NOT NULL,
    word_count      INTEGER NOT NULL DEFAULT 0,
    context         TEXT,
    max_length      INTEGER,
    priority        SMALLINT NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(component_id, key)
);

CREATE INDEX idx_tu_component ON translation_unit(component_id);
CREATE INDEX idx_tu_source_hash ON translation_unit(source_hash);

CREATE TABLE translation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    translation_unit_id UUID NOT NULL REFERENCES translation_unit(id) ON DELETE CASCADE,
    language_id     UUID NOT NULL REFERENCES language(id),
    target_text     TEXT,
    state           VARCHAR(20) NOT NULL DEFAULT 'untranslated',
    translator_id   UUID REFERENCES app_user(id),
    reviewer_id     UUID REFERENCES app_user(id),
    mt_engine       VARCHAR(50),
    mt_confidence   REAL,
    translated_at   TIMESTAMPTZ,
    reviewed_at     TIMESTAMPTZ,
    approved_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(translation_unit_id, language_id)
);

CREATE INDEX idx_translation_tu ON translation(translation_unit_id);
CREATE INDEX idx_translation_lang ON translation(language_id);
CREATE INDEX idx_translation_state ON translation(state);
```

### Translation Memory & Glossary

```sql
CREATE TABLE translation_memory (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    source_language_id UUID NOT NULL REFERENCES language(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE tm_entry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    translation_memory_id UUID NOT NULL REFERENCES translation_memory(id) ON DELETE CASCADE,
    source_text     TEXT NOT NULL,
    source_hash     VARCHAR(64) NOT NULL,
    target_text     TEXT NOT NULL,
    target_language_id UUID NOT NULL REFERENCES language(id),
    domain          VARCHAR(100),
    usage_count     INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_tm_entry_hash ON tm_entry(source_hash, target_language_id);

CREATE TABLE glossary (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    domain          VARCHAR(100),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE glossary_term (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    glossary_id     UUID NOT NULL REFERENCES glossary(id) ON DELETE CASCADE,
    concept_id      VARCHAR(255),
    language_id     UUID NOT NULL REFERENCES language(id),
    term            VARCHAR(500) NOT NULL,
    term_type       VARCHAR(30) NOT NULL DEFAULT 'preferred',
    part_of_speech  VARCHAR(20),
    definition      TEXT,
    is_deprecated   BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_glossary_term_glossary ON glossary_term(glossary_id);
CREATE INDEX idx_glossary_term_lang ON glossary_term(language_id);
CREATE INDEX idx_glossary_term_text ON glossary_term(term text_pattern_ops);
```

### Workflow, Comments, Audit

```sql
CREATE TABLE workflow_template (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    stages          JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE workflow_task (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    translation_id  UUID NOT NULL REFERENCES translation(id) ON DELETE CASCADE,
    stage_id        VARCHAR(100) NOT NULL,
    assignee_id     UUID REFERENCES app_user(id),
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    result          JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
);

CREATE INDEX idx_wf_task_translation ON workflow_task(translation_id);
CREATE INDEX idx_wf_task_assignee ON workflow_task(assignee_id);
CREATE INDEX idx_wf_task_status ON workflow_task(status);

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

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    actor_id        UUID REFERENCES app_user(id),
    action          VARCHAR(100) NOT NULL,
    resource_type   VARCHAR(50) NOT NULL,
    resource_id     UUID NOT NULL,
    changes         JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_org ON audit_log(organization_id);
CREATE INDEX idx_audit_resource ON audit_log(resource_type, resource_id);
CREATE INDEX idx_audit_created ON audit_log(created_at);
```

## Example Graph Queries

### Find all translations affected by a deprecated glossary term

```sql
-- "Term 'API token' is deprecated in favor of 'API key'. Which translations use the old term?"
WITH deprecated_term AS (
    SELECT gn.id AS term_node_id
    FROM graph_node gn
    JOIN glossary_term gt ON gn.entity_id = gt.id AND gn.node_type = 'term'
    WHERE gt.term = 'API token' AND gt.is_deprecated = true
)
SELECT t.id AS translation_id,
       tu.key,
       t.target_text,
       l.bcp47_tag AS language,
       ge.properties->>'context' AS usage_context
FROM deprecated_term dt
JOIN graph_edge ge ON ge.target_node_id = dt.term_node_id AND ge.edge_type = 'USES_TERM'
JOIN graph_node src ON ge.source_node_id = src.id AND src.node_type = 'translation'
JOIN translation t ON src.entity_id = t.id
JOIN translation_unit tu ON t.translation_unit_id = tu.id
JOIN language l ON t.language_id = l.id;
```

### Find best translator for a language pair and domain (skill matching)

```sql
-- Infer translator expertise from correction history in the graph
WITH translator_scores AS (
    SELECT u.id AS user_id,
           u.display_name,
           lang_edge.properties->>'proficiency' AS proficiency,
           domain_edge.weight AS domain_strength,
           COUNT(corr_edge.id) AS correction_count,
           AVG((corr_edge.properties->>'edit_distance')::real) AS avg_edit_distance
    FROM app_user u
    JOIN graph_node un ON un.entity_id = u.id AND un.node_type = 'user'
    -- User has language expertise
    JOIN graph_edge lang_edge ON lang_edge.source_node_id = un.id
         AND lang_edge.edge_type = 'EXPERT_IN'
    JOIN graph_node lang_node ON lang_edge.target_node_id = lang_node.id
         AND lang_node.node_type = 'language'
    JOIN language l ON lang_node.entity_id = l.id AND l.bcp47_tag = 'de-DE'
    -- User has domain expertise
    LEFT JOIN graph_edge domain_edge ON domain_edge.source_node_id = un.id
         AND domain_edge.edge_type = 'SPECIALIZES_IN'
         AND domain_edge.properties->>'domain' = 'legal'
    -- User's correction history
    LEFT JOIN graph_edge corr_edge ON corr_edge.source_node_id = un.id
         AND corr_edge.edge_type = 'CORRECTED'
    GROUP BY u.id, u.display_name, lang_edge.properties->>'proficiency', domain_edge.weight
)
SELECT user_id, display_name, proficiency, domain_strength,
       correction_count, avg_edit_distance
FROM translator_scores
ORDER BY domain_strength DESC NULLS LAST, avg_edit_distance ASC NULLS LAST
LIMIT 5;
```

### Cross-project terminology consistency check

```sql
-- Find terms used inconsistently across projects in the same organization
WITH term_usage AS (
    SELECT gt.term,
           gt.language_id,
           l.bcp47_tag,
           p.id AS project_id,
           p.name AS project_name,
           COUNT(DISTINCT ge.source_node_id) AS usage_count
    FROM glossary_term gt
    JOIN graph_node tn ON tn.entity_id = gt.id AND tn.node_type = 'term'
    JOIN graph_edge ge ON ge.target_node_id = tn.id AND ge.edge_type = 'USES_TERM'
    JOIN graph_node trans_node ON ge.source_node_id = trans_node.id
    JOIN translation t ON trans_node.entity_id = t.id
    JOIN translation_unit tu ON t.translation_unit_id = tu.id
    JOIN component c ON tu.component_id = c.id
    JOIN project p ON c.project_id = p.id
    JOIN language l ON gt.language_id = l.id
    WHERE gt.glossary_id IN (
        SELECT id FROM glossary WHERE organization_id = :org_id
    )
    GROUP BY gt.term, gt.language_id, l.bcp47_tag, p.id, p.name
)
SELECT term, bcp47_tag,
       array_agg(DISTINCT project_name) AS used_in_projects,
       SUM(usage_count) AS total_uses
FROM term_usage
GROUP BY term, bcp47_tag
HAVING COUNT(DISTINCT project_id) > 1
ORDER BY total_uses DESC;
```

### Locale fallback via ltree hierarchy

```sql
-- Find the closest available translation for zh-Hant-TW using CLDR locale hierarchy
-- Hierarchy: und.Hant.zh.TW -> und.Hant.zh -> und.Hant -> und
SELECT t.target_text, l.bcp47_tag,
       nlevel(l.locale_path) AS specificity
FROM translation t
JOIN language l ON t.language_id = l.id
WHERE t.translation_unit_id = :unit_id
  AND l.locale_path @> 'und.Hant'  -- ancestor match
  AND t.state IN ('approved', 'reviewed')
ORDER BY nlevel(l.locale_path) DESC  -- most specific first
LIMIT 1;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Graph Layer | 2 | graph_node, graph_edge (the relationship backbone) |
| Organization & Users | 3 | org, users, members |
| Languages | 1 | with ltree locale hierarchy |
| Projects & Components | 3 | project, project_language, component |
| Translation Units | 2 | units, translations |
| Translation Memory | 2 | TM, entries |
| Glossary | 2 | glossary, terms |
| Workflow | 2 | templates, tasks |
| Comments | 1 | threaded comments |
| Audit | 1 | audit log |
| **Total** | **19** | Plus graph edges grow with usage |

---

## Key Design Decisions

1. **Graph layer as an overlay, not a replacement** for relational tables. The `graph_node` table contains references (`entity_id`) back to relational tables, not copies of data. This means normal CRUD operations use the relational tables for performance, and graph traversals are used for analytical and AI-powered queries.

2. **`ltree` for locale hierarchy** enables CLDR-style locale fallback (zh-Hant-TW falls back to zh-Hant, then zh, then root) using PostgreSQL's native `@>` ancestor operator. This is more efficient than application-level fallback logic.

3. **Edge types encode domain semantics** -- `USES_TERM`, `TRANSLATED_BY`, `CORRECTED`, `SPECIALIZES_IN` make the graph self-documenting. New relationship types can be added without schema changes (just new edge_type values).

4. **Edge weight for relationship strength** enables weighted traversals. A translator with `EXPERT_IN` weight 0.95 for German is preferred over one with weight 0.6. TM match percentage, QA severity, and domain expertise all map to edge weight.

5. **Graph edge properties as JSONB** carry relationship-specific metadata without separate tables. A `MATCHED_FROM_TM` edge stores `{"match_percentage": 95, "match_type": "fuzzy"}`. A `CORRECTED` edge stores `{"edit_distance": 3, "pe_type": "light"}`.

6. **Dual indexing strategy**: relational indexes for operational queries (list translations by state, filter by language), GiST indexes on `ltree` for hierarchical queries, and GIN indexes on graph_node/edge properties for graph-analytical queries.

7. **Graph enables AI features** that are hard in pure relational models: translator skill inference (traverse CORRECTED edges by domain to score expertise), terminology impact analysis (cascade from deprecated term through USES_TERM edges to affected translations), and risk propagation (if a high-risk segment references another segment via DEPENDS_ON, propagate risk level).

8. **Migration path to dedicated graph database**: the `graph_node`/`graph_edge` table structure maps directly to property graph databases (Neo4j, Amazon Neptune). If graph query volume outgrows PostgreSQL, the graph layer can be migrated to a dedicated engine without changing the relational core.
