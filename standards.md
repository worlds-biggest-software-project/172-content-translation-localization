# Standards & API Reference

> Project: Content Translation & Localization · Generated: 2026-05-03

## Industry Standards & Specifications

### ISO Standards

- **ISO 17100:2015 — Translation Services Requirements** — The primary ISO standard for translation service quality; specifies requirements for competencies of translators, revisers, and reviewers; technical and physical resource requirements; defines the translation process workflow from pre-production through post-production; required for ISO 17100-certified translation service providers. URL: https://www.iso.org/standard/59149.html

- **ISO 18587:2017 — Post-editing of Machine Translation Output** — ISO standard governing the quality of post-editing (PE) of machine translation (MT) output; defines full PE (producing output matching human translation quality) and light PE (producing good-enough output); critical for AI-assisted translation workflows combining LLM output with human review. URL: https://www.iso.org/standard/62970.html

- **ISO 30042:2019 — TermBase eXchange (TBX)** — ISO standard defining TBX (TermBase eXchange) v3.0, the XML format for exchanging terminology data (glossaries, term bases) between CAT tools, TMS platforms, and terminology management systems; used alongside TMX for complete localisation asset portability. URL: https://www.iso.org/standard/62510.html

- **ISO 21720:2024 — XLIFF (XML Localization Interchange File Format)** — ISO standardisation of XLIFF 2.1 (approved as ISO standard in July 2024); the machine-readable XML format for passing localizable content between tools in the localisation pipeline. URL: https://www.iso.org/standard/71490.html

- **ISO/IEC 27001:2022** — Information security management; governs data handling for translation platforms processing confidential content (unreleased product copy, legal documents, medical content); Annex A A.13.2 (Information transfer) is directly applicable. URL: https://www.iso.org/standard/82875.html

### W3C & IETF Standards

- **OASIS XLIFF 2.2 (March 2025)** — Current XLIFF specification (XLIFF 2.2 became an OASIS Specification on March 13, 2025); the XML-based bitext format for standardising how localizable data passes between tools in the localisation process; all major TMS platforms (Phrase, Lokalise, Crowdin) support XLIFF 2.x import/export. URL: https://docs.oasis-open.org/xliff/xliff-core/v2.2/

- **TMX 1.4b — Translation Memory eXchange** — OASIS/GALA standard for exchanging Translation Memory (TM) data between CAT tools and TMS platforms; the universal format for TM portability (even when native formats differ); TM can be merged from different tools using TMX. URL: https://www.gala-global.org/tmx14b

- **RFC 5646 — BCP 47: Tags for Identifying Languages** — IETF standard defining the syntax for language tags (e.g., `en-US`, `zh-Hant-TW`, `pt-BR`); used universally by all localisation tools, web frameworks, and operating systems for identifying language/locale combinations. URL: https://datatracker.ietf.org/doc/html/rfc5646

- **RFC 6749 — OAuth 2.0** — Authorization framework used by Phrase, Lokalise, Crowdin, and Weblate for third-party integrations and API access authorization. URL: https://datatracker.ietf.org/doc/html/rfc6749

- **RFC 7519 — JSON Web Token (JWT)** — Used in translation platform API authentication tokens. URL: https://datatracker.ietf.org/doc/html/rfc7519

- **W3C ITS (Internationalization Tag Set) 2.0** — W3C standard for integrating localisation metadata into HTML5 and XML documents; defines `translate` attribute, terminology annotations, and locale filter rules; used in XML/HTML content workflows to control which content should be translated. URL: https://www.w3.org/TR/its20/

### Data Model & API Specifications

- **Unicode CLDR (Common Locale Data Repository)** — The largest and most extensive standard repository of locale data maintained by the Unicode Consortium; provides plural rules, number formats, date/time formats, currency data, and territory names for all supported locales; fundamental building block for all i18n software. URL: https://cldr.unicode.org/

- **Unicode MessageFormat 2.0 (MF2)** — Unicode Technical Standard for a new message formatting specification; successor to ICU MessageFormat; developed by Unicode CLDR TC/MFWG; designed to enable round-tripping with XLIFF 2.x for interoperable localisation workflows; in active development for 2025-2026 finalisation. URL: https://unicode.org/reports/tr35/tr35-messageFormat.html

- **ICU MessageFormat** — De facto standard for pluralisation and parameter interpolation in software strings (used by Java, JavaScript, PHP, iOS, Android); predecessor to Unicode MF2; widely supported across TMS platforms and i18n libraries (i18next, react-intl, FormatJS). URL: https://unicode-org.github.io/icu/userguide/format_parse/messages/

- **GNU gettext / PO Format** — The foundational localisation format for open-source software; `.pot` template files and `.po` translation files; supported by virtually every TMS platform; msgfmt compiler for producing binary `.mo` files. URL: https://www.gnu.org/software/gettext/

- **OpenAPI 3.1** — Used by Phrase, Lokalise, and Crowdin to describe their REST management APIs; enables SDK code generation and CI/CD integration of translation workflows. URL: https://spec.openapis.org/oas/latest.html

- **JSON i18n Formats** — Multiple JSON-based localisation file formats: `i18next` JSON (most widely used in JavaScript), `Fluent` (Mozilla, FTL format), `ARB` (Flutter), `Android strings.xml`, `iOS `.strings` / `.stringsdict`; TMS platforms support import/export of all major formats.

### Security & Authentication Standards

- **GDPR Article 28 — Processor Requirements** — Translation service providers (including SaaS TMS platforms) processing personal data in translated content must sign Data Processing Agreements (DPAs); relevant for translating legal documents, medical records, HR content, and customer communications. URL: https://gdpr-info.eu/art-28-gdpr/

- **GDPR Article 32 — Security of Processing** — Translation platforms handling confidential content must implement appropriate encryption, access controls, and audit logging; particularly important for legal, medical, and financial translation workflows. URL: https://gdpr-info.eu/art-32-gdpr/

- **SOC 2 Type II** — Required enterprise compliance for SaaS TMS platforms; Phrase, Lokalise, and Crowdin maintain SOC 2 Type II reports. URL: https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2

- **SAML 2.0 / OIDC** — Required for enterprise SSO integration in TMS platforms; Phrase, Lokalise, and Crowdin support SAML 2.0 for corporate identity provider integration. URL: https://docs.oasis-open.org/security/saml/v2.0/

- **SCIM 2.0 (RFC 7643/7644)** — Used for automated user provisioning and deprovisioning in enterprise TMS deployments. URL: https://datatracker.ietf.org/doc/html/rfc7643

- **OWASP API Security Top 10 (2023)** — Governs REST API security for TMS management APIs; API1 (Broken Object Level Authorization) is critical for multi-tenant TMS platforms with multiple client projects and translation memories. URL: https://owasp.org/API-Security/

### MCP Server Specifications

Translation and localisation platforms are among the early adopters of MCP integration in 2025-2026:

- **Phrase MCP Server (Official)** — Phrase provides an official MCP Server with ready-to-use tools for both Phrase Strings and Phrase TMS; configurable with API tokens for both products; compatible with Claude, Cursor, Codex, and any MCP client; enables AI agents to manage translations, strings, TM lookups, and QA checks programmatically. URL: https://developers.phrase.com/en/guides/mcp

- **Lokalise MCP Pattern** — Lokalise leverages MCP connectivity to automate translation workflows: TM application, QA checks, approvals, and publishing; REST API and webhook-based MCP server patterns supported. URL: https://lokalise.com/product/api-translation/

- **AI Translation + MCP Pattern (2025-2026)** — Emerging architecture: AI agents use MCP servers to query TMS APIs for current string status, submit machine-translated strings for review, apply Translation Memory matches, and trigger quality assurance checks — enabling fully automated AI-first localisation pipelines with human review gates.

---

## Similar Products — Developer Documentation & APIs

### Phrase (formerly Transifex/Memsource)

- **Description:** Enterprise TMS platform combining Phrase Strings (software localisation) and Phrase TMS (document/content translation); official MCP server; CI/CD integrations; REST API for complete workflow automation; AI translation with MT from multiple providers.
- **API Documentation:** https://developers.phrase.com/en/reference/
- **Phrase Strings API:** https://developers.phrase.com/en/reference/strings-api
- **Phrase TMS API:** https://developers.phrase.com/en/reference/tms-api
- **MCP Server:** https://developers.phrase.com/en/guides/mcp
- **SDKs/Libraries:** phrase (Node.js CLI); phrase-go (Go); phrase-java; phrase-ruby; phrase-python; Phrase GitHub Actions
- **Developer Guide:** https://developers.phrase.com/
- **Standards:** REST/JSON, OpenAPI 3.1, OAuth 2.0, API token auth, Webhooks, XLIFF 2.x, TMX, TBX, PO/POT, JSON i18n
- **Authentication:** OAuth 2.0; API token (per user or project)

### Lokalise

- **Description:** Cloud-based TMS focused on developer workflow integration; REST API for complete localisation management; GitHub/GitLab/Bitbucket native integrations; AI translation (GPT-4o, DeepL, Google, Azure); Lokalise Apps marketplace.
- **API Documentation:** https://developers.lokalise.com/reference/lokalise-rest-api
- **Developer Hub:** https://developers.lokalise.com/
- **SDKs/Libraries:** lokalise-node; lokalise-go; lokalise-python; lokalise-php; lokalise-ruby; Lokalise CLI
- **Developer Guide:** https://developers.lokalise.com/
- **Standards:** REST/JSON, OpenAPI, OAuth 2.0, API token auth, Webhooks, XLIFF 2.x, TMX, TBX, PO/POT, JSON i18n, SAML 2.0 (Enterprise)
- **Authentication:** API token; OAuth 2.0 for third-party integrations

### Crowdin

- **Description:** Localisation platform strong in open-source community translation and agile software teams; GitHub/GitLab/Bitbucket integrations; REST API v2; Crowdin CLI; supports 70+ file formats; AI translation integration (OpenAI GPT-4o, Claude, DeepL, Google Translate, Azure AI).
- **API Documentation:** https://support.crowdin.com/developer/api/
- **SDKs/Libraries:** crowdin-cli; crowdin-node-sdk; crowdin-java-client; crowdin-swift-sdk; crowdin-android-sdk
- **Developer Guide:** https://support.crowdin.com/
- **Standards:** REST/JSON (v2), OpenAPI, OAuth 2.0, API token auth, Webhooks, XLIFF 2.x, TMX, TBX, PO/POT, JSON i18n, SAML 2.0 (Enterprise)
- **Authentication:** API token; OAuth 2.0

### DeepL API

- **Description:** Leading machine translation API with state-of-the-art quality for European languages; REST API for text and document translation; DeepL Pro and DeepL API plans; widely used as the MT engine integrated into TMS platforms (Lokalise, Crowdin, Phrase).
- **API Documentation:** https://www.deepl.com/en/docs-api/
- **SDKs/Libraries:** deepl-python; deepl-node; deepl-java; deepl-php; deepl-dotnet; deepl-go; deepl-ruby
- **Developer Guide:** https://www.deepl.com/en/docs-api/
- **Standards:** REST/JSON, OpenAPI, API key auth, XLIFF 1.2/2.x translation
- **Authentication:** API key (DeepL-Auth-Key header)

### Weblate (Open Source)

- **Description:** Open-source (GPLv3) web-based translation tool for software and documentation; REST API and GraphQL API; supports PO/POT, XLIFF, JSON, iOS/Android formats; Git-based workflow; strong in open-source project community translation; self-hosted.
- **API Documentation:** https://docs.weblate.org/en/latest/api.html
- **SDKs/Libraries:** wlc (Weblate CLI, Python); python-weblate; REST API (JSON); GraphQL API
- **Developer Guide:** https://docs.weblate.org/
- **Standards:** REST/JSON, GraphQL, OpenAPI, OAuth 2.0, LDAP, SAML 2.0, XLIFF, PO/POT, TMX, TBX, JSON i18n, GPLv3 licence
- **Authentication:** API token; OAuth 2.0; SAML 2.0 (LDAP/SSO)

### Smartling

- **Description:** Enterprise translation management platform focused on brand voice consistency and content operations; Strings API and Documents API; Translation Memory and terminology management; Translation Workflow automation with human reviewer routing.
- **API Documentation:** https://www.smartling.com/software/integrations/ (developer portal requires account)
- **SDKs/Libraries:** smartling-api-sdk-java; smartling-api-sdk-swift; PHP SDK; REST API (JSON)
- **Developer Guide:** Smartling developer portal (account required)
- **Standards:** REST/JSON, OpenAPI, OAuth 2.0, XLIFF 2.x, TMX, TBX, JSON i18n, SAML 2.0 (Enterprise)
- **Authentication:** OAuth 2.0 (client credentials); user token

### Lingohub

- **Description:** Developer-focused TMS with CI/CD integrations; REST API; support for 70+ file formats; AI pre-translation; strong in agile software development localisation workflows.
- **API Documentation:** https://developer.lingohub.com/
- **SDKs/Libraries:** lingohub-cli; REST API (JSON)
- **Developer Guide:** https://developer.lingohub.com/
- **Standards:** REST/JSON, OpenAPI, OAuth 2.0, Webhooks, XLIFF 2.x, PO/POT, JSON i18n
- **Authentication:** OAuth 2.0; API token

---

## Notes

- **XLIFF 2.2 (March 2025)** and **ISO 21720:2024 (XLIFF 2.1)**: The localisation industry standardised on XLIFF 2.x; XLIFF 2.2 (OASIS Specification, March 2025) is the current state of the art; new platforms should implement full XLIFF 2.2 import/export for maximum interoperability.

- **Phrase MCP Server as the 2026 leading TMS integration**: Phrase's official MCP server (developers.phrase.com/en/guides/mcp) covering both Phrase Strings and Phrase TMS is the most mature TMS MCP integration; enables AI-native localisation workflows where AI agents manage the full translation pipeline.

- **Unicode MessageFormat 2.0**: MF2 is the successor to ICU MessageFormat and is designed for XLIFF 2 round-trip compatibility; currently in active development at Unicode; new i18n platforms should monitor MF2 finalisation and plan for migration from ICU MessageFormat.

- **BCP 47 (RFC 5646) as the universal language tag standard**: All localisation platforms, web APIs, and operating systems use BCP 47 language tags; correct BCP 47 implementation (including script codes `zh-Hant`, region subtags `pt-BR`, variant subtags) is essential for proper locale matching and pluralisation.

- **AI + human hybrid as the 2026 default**: ISO 18587 (post-editing of MT) combined with AI translation engines (DeepL, GPT-4o, Claude) represents the standard production workflow; CAT tools and TMS platforms have fully integrated AI MT as the first step with human review/post-editing as the quality gate.

- **Open-source landscape**: Weblate (GPLv3) is the leading open-source TMS; Pootle (GPL) and Moses (LGPL, MT engine) are mature but less maintained alternatives; the Okapi Framework (Apache 2.0) provides the reference implementation of XLIFF, TMX, and TBX processing pipelines for custom localisation toolchains.
