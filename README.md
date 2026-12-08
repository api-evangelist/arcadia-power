# Arcadia

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Arcadia is a clean-energy access and energy-intelligence company that operates Arc, a utility data platform giving developers programmatic access to utility bills, statements, meters, interval (15-minute) usage data, tariff rates, and provider metadata across thousands of US and international utilities. Arc combines the Plug API for utility data, Arcadia Connect for hosted credential collection and MFA, Signal for tariff and rate calculations, and webhooks for asynchronous events. Arcadia powers solar and storage modeling, EV charging, energy management, property management, and carbon accounting for customers including Ford, EVgo, Enphase, Oracle, UPS, Conagra, Penske, and ~25% of the Fortune 500. In April 2026 Arcadia acquired ENGIE Impact, adding utility bill management, energy procurement advisory, and sustainability reporting capabilities.

**Areas:** Energy · Clean Energy · Utility Data · Climate · Sustainability · Carbon Accounting · Solar · Storage · EV Charging · Decarbonization · Energy Intelligence · Utilities

## Arcadia on APIs.io

Everything profiled for Arcadia is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/arcadia-power/](https://apis.io/providers/arcadia-power/)** — or go straight to one of the APIs or properties below.

### APIs (22)

- [Arcadia Connect API](https://apis.io/apis/arcadia-power/arcadia-connect-api/) — Arcadia Connect is a hosted credential-collection web experience that handles utility account onboarding — credential capture, MFA flows, one-time…
- [Arcadia Signal API](https://apis.io/apis/arcadia-power/arcadia-signal-api/) — Arcadia Signal provides utility tariff and energy rate data and calculations for use in cost-benefit analyses, bill audits, project forecasting, and…
- [Arcadia Webhooks API](https://apis.io/apis/arcadia-power/arcadia-webhooks-api/) — List, retrieve, and resend webhooks for asynchronous Plug platform events including statement availability, meter activation, interval data readiness, and…
- [Arcadia Utility Cloud API (Legacy)](https://apis.io/apis/arcadia-power/arcadia-utility-cloud-api/) — The legacy Utility Cloud REST API — predecessor to the Plug API — still documented for existing integrations. New integrations should use the Plug API; the…
- [Arcadia Accounts API](https://apis.io/apis/arcadia-power/arcadia-power-accounts-api/) — Utility accounts discovered for a credential.
- [Arcadia Credentials API](https://apis.io/apis/arcadia-power/arcadia-power-credentials-api/) — Utility-login credentials used to pull data on behalf of customers.
- [Arcadia Files API](https://apis.io/apis/arcadia-power/arcadia-power-files-api/) — Source documents (PDFs, etc.) for statements and other artifacts.
- [Arcadia Intervals API](https://apis.io/apis/arcadia-power/arcadia-power-intervals-api/) — Time-series consumption data, typically 15-minute resolution.
- [Arcadia Meters API](https://apis.io/apis/arcadia-power/arcadia-power-meters-api/) — Individual measurement devices associated with accounts and sites.
- [Arcadia Providers API](https://apis.io/apis/arcadia-power/arcadia-power-providers-api/) — Utility providers supported by the platform.
- [Arcadia Sites API](https://apis.io/apis/arcadia-power/arcadia-power-sites-api/) — Physical service locations grouping meters and accounts.
- [Arcadia Statements API](https://apis.io/apis/arcadia-power/arcadia-power-statements-api/) — Utility bills / statements pulled from the provider.
- [Arcadia Webhooks API](https://apis.io/apis/arcadia-power/arcadia-power-webhooks-api/) — Asynchronous events for statement, meter, and credential lifecycle.
- [Arcadia API Keys API](https://apis.io/apis/arcadia-power/arcadia-power-api-keys-api/) — The API Keys API from Arcadia — 3 operation(s) for api keys.
- [Arcadia Authentication API](https://apis.io/apis/arcadia-power/arcadia-power-authentication-api/) — The Authentication API from Arcadia — 1 operation(s) for authentication.
- [Arcadia Business Units API](https://apis.io/apis/arcadia-power/arcadia-power-business-units-api/) — The Business Units API from Arcadia — 4 operation(s) for business units.
- [Arcadia Custom Data API](https://apis.io/apis/arcadia-power/arcadia-power-custom-data-api/) — The Custom Data API from Arcadia — 2 operation(s) for custom data.
- [Arcadia Deletion API](https://apis.io/apis/arcadia-power/arcadia-power-deletion-api/) — The Deletion API from Arcadia — 6 operation(s) for deletion.
- [Arcadia Discovered Statements API](https://apis.io/apis/arcadia-power/arcadia-power-discovered-statements-api/) — The Discovered Statements API from Arcadia — 5 operation(s) for discovered statements.
- [Arcadia Downloads API](https://apis.io/apis/arcadia-power/arcadia-power-downloads-api/) — The Downloads API from Arcadia — 3 operation(s) for downloads.
- [Arcadia Expected Accounts API](https://apis.io/apis/arcadia-power/arcadia-power-expected-accounts-api/) — The Expected Accounts API from Arcadia — 1 operation(s) for expected accounts.
- [Arcadia Sandbox Statements API](https://apis.io/apis/arcadia-power/arcadia-power-sandbox-statements-api/) — The Sandbox Statements API from Arcadia — 1 operation(s) for sandbox statements.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Arcadia Power Webhooks](https://apis.io/asyncapis/arcadia-power/arcadia-power-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Arcadia Agentic Access](https://apis.io/agentic-access/arcadia-power/arcadia-power-agentic-access/)

#### JSON Schema (3)

The data models the API reads and writes.

- [Arcadia Interval Series](https://apis.io/schemas/arcadia-power/arcadia-interval/)
- [Arcadia Meter](https://apis.io/schemas/arcadia-power/arcadia-meter/)
- [Arcadia Statement](https://apis.io/schemas/arcadia-power/arcadia-statement/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Arcadia Power Context](https://apis.io/jsonld/arcadia-power/arcadia-power-context/)

#### Collections (23)

Postman and Open Collection request collections.

- [Arcadia Plug API](https://apis.io/collections/arcadia-power/open-arcadia-plug-api/)
- [Arcadia Plug Accounts API](https://apis.io/collections/arcadia-power/open-arcadia-power-accounts-api/)
- [Arcadia Plug Accounts Credentials API](https://apis.io/collections/arcadia-power/open-arcadia-power-credentials-api/)
- [Arcadia Plug Accounts Files API](https://apis.io/collections/arcadia-power/open-arcadia-power-files-api/)
- [Arcadia Plug Accounts Intervals API](https://apis.io/collections/arcadia-power/open-arcadia-power-intervals-api/)
- [Arcadia Plug Accounts Meters API](https://apis.io/collections/arcadia-power/open-arcadia-power-meters-api/)
- [Arcadia Plug Accounts OAuth API](https://apis.io/collections/arcadia-power/open-arcadia-power-oauth-api/)
- [Arcadia Plug Accounts Organizations API](https://apis.io/collections/arcadia-power/open-arcadia-power-organizations-api/)
- [Arcadia Plug Accounts Providers API](https://apis.io/collections/arcadia-power/open-arcadia-power-providers-api/)
- [Arcadia Plug Accounts Sites API](https://apis.io/collections/arcadia-power/open-arcadia-power-sites-api/)
- [Arcadia Plug Accounts Statements API](https://apis.io/collections/arcadia-power/open-arcadia-power-statements-api/)
- [Arcadia Plug Accounts Webhooks API](https://apis.io/collections/arcadia-power/open-arcadia-power-webhooks-api/)
- [Arcadia Plug Accounts API](https://apis.io/collections/arcadia-power/postman-arcadia-power-accounts-api/)
- [Arcadia Plug Accounts Credentials API](https://apis.io/collections/arcadia-power/postman-arcadia-power-credentials-api/)
- [Arcadia Plug Accounts Files API](https://apis.io/collections/arcadia-power/postman-arcadia-power-files-api/)
- [Arcadia Plug Accounts Intervals API](https://apis.io/collections/arcadia-power/postman-arcadia-power-intervals-api/)
- [Arcadia Plug Accounts Meters API](https://apis.io/collections/arcadia-power/postman-arcadia-power-meters-api/)
- [Arcadia Plug Accounts OAuth API](https://apis.io/collections/arcadia-power/postman-arcadia-power-oauth-api/)
- [Arcadia Plug Accounts Organizations API](https://apis.io/collections/arcadia-power/postman-arcadia-power-organizations-api/)
- [Arcadia Plug Accounts Providers API](https://apis.io/collections/arcadia-power/postman-arcadia-power-providers-api/)
- [Arcadia Plug Accounts Sites API](https://apis.io/collections/arcadia-power/postman-arcadia-power-sites-api/)
- [Arcadia Plug Accounts Statements API](https://apis.io/collections/arcadia-power/postman-arcadia-power-statements-api/)
- [Arcadia Plug Accounts Webhooks API](https://apis.io/collections/arcadia-power/postman-arcadia-power-webhooks-api/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [Arcadia — jsonschema rules](https://apis.io/rules/arcadia-power/arcadia-power-jsonschema-spectral-rules/)
- [Arcadia API Rules](https://apis.io/rules/arcadia-power/arcadia-power-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [Arcadia Authentication](https://apis.io/security/arcadia-power/arcadia-power-authentication/)
- [Arcadia Domain Security](https://apis.io/security/arcadia-power/arcadia-power-domain-security/)
- [Arcadia Trust Center](https://apis.io/security/arcadia-power/arcadia-power-trust-center/)
- [Arcadia Vulnerability Disclosure](https://apis.io/security/arcadia-power/arcadia-power-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Arcadia Scopes](https://apis.io/scopes/arcadia-power/arcadia-power-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Arcadia Plans Pricing](https://apis.io/plans/arcadia-power/arcadia-power-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Arcadia Rate Limits](https://apis.io/rate-limits/arcadia-power/arcadia-power-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Arcadia Finops](https://apis.io/finops/arcadia-power/arcadia-power-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.arcadia.com/)
- [Documentation](https://docs.arcadia.com/)
- [Getting started](https://docs.arcadia.com/docs/api-quick-start-guide)
- [Changelog](https://docs.arcadia.com/changelog)
- [Blog](https://www.arcadia.com/blog)
- [Security](https://www.arcadia.com/security)
- [Compliance](https://www.arcadia.com/security)
- [GitHub](https://github.com/arcadiapower)

## API Evangelist rating

**Kin Score 44.6** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 58.9 |
| Contract quality | 69.1 |
| Contract governance | 9.8 |
| Operational transparency | 35.7 |
| Developer ergonomics | 46.4 |
| Access clarity | 27.7 |

**Agent readiness 32.3** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | negotiable (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 23.0** — Energy & Utilities

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/arcadia-power/](https://apis.io/providers/arcadia-power/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Arcadia: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/arcadia-power/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
