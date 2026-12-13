# Spaceflight News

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

The Spaceflight News API (SNAPI) by The Space Devs (TSD) is the most complete and up-to-date open spaceflight news API. It aggregates articles, blogs, and reports from 40+ news sites (NASA, ESA, SpaceX, Spaceflight Now, SpaceNews, Ars Technica, Reuters, and more) and exposes them through a public REST API (and a GraphQL endpoint). The project is open source under AGPL-3.0, runs on community Patreon funding, and is integrated with the Launch Library 2 API so any article can be linked to a specific launch or event.

**Areas:** News · Space · Spaceflight · Aerospace · Open Source · Launches · Public APIs

## Spaceflight News on APIs.io

Everything profiled for Spaceflight News is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/spaceflight-news/](https://apis.io/providers/spaceflight-news/)** — or go straight to one of the APIs or properties below.

### APIs (5)

- [Launch Library 2 API](https://apis.io/apis/spaceflight-news/launch-library-2-api/) — Sister API by The Space Devs, used by SNAPI to relate news articles to specific launches and events. Provides upcoming/previous launch data, events,…
- [Spaceflight News Articles API](https://apis.io/apis/spaceflight-news/spaceflight-news-articles-api/) — News articles aggregated from 40+ spaceflight news sites.
- [Spaceflight News Blogs API](https://apis.io/apis/spaceflight-news/spaceflight-news-blogs-api/) — Blog posts and longform commentary from spaceflight publishers.
- [Spaceflight News Info API](https://apis.io/apis/spaceflight-news/spaceflight-news-info-api/) — API metadata, version, and the list of currently imported news sites.
- [Spaceflight News Reports API](https://apis.io/apis/spaceflight-news/spaceflight-news-reports-api/) — Official mission, program, and agency reports.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### GraphQL (1)

GraphQL schemas.

- [Spaceflight News GraphQL API](https://apis.io/graphqls/spaceflight-news/spaceflight-news-graphql/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Spaceflight News Agentic Access](https://apis.io/agentic-access/spaceflight-news/spaceflight-news-agentic-access/)

#### JSON Schema (11)

The data models the API reads and writes.

- [Article](https://apis.io/schemas/spaceflight-news/spaceflight-news-article/)
- [Author](https://apis.io/schemas/spaceflight-news/spaceflight-news-author/)
- [Blog](https://apis.io/schemas/spaceflight-news/spaceflight-news-blog/)
- [Event](https://apis.io/schemas/spaceflight-news/spaceflight-news-event/)
- [Info](https://apis.io/schemas/spaceflight-news/spaceflight-news-info/)
- [Launch](https://apis.io/schemas/spaceflight-news/spaceflight-news-launch/)
- [PaginatedArticleList](https://apis.io/schemas/spaceflight-news/spaceflight-news-paginated-article-list/)
- [PaginatedBlogList](https://apis.io/schemas/spaceflight-news/spaceflight-news-paginated-blog-list/)
- [PaginatedReportList](https://apis.io/schemas/spaceflight-news/spaceflight-news-paginated-report-list/)
- [Report](https://apis.io/schemas/spaceflight-news/spaceflight-news-report/)
- [Socials](https://apis.io/schemas/spaceflight-news/spaceflight-news-socials/)

#### JSON Structure (11)

Data models expressed in JSON Structure.

- [Spaceflight News Article Structure](https://apis.io/json-structure/spaceflight-news/spaceflight-news-article-structure/)
- [Spaceflight News Author Structure](https://apis.io/json-structure/spaceflight-news/spaceflight-news-author-structure/)
- [Spaceflight News Blog Structure](https://apis.io/json-structure/spaceflight-news/spaceflight-news-blog-structure/)
- [Spaceflight News Event Structure](https://apis.io/json-structure/spaceflight-news/spaceflight-news-event-structure/)
- [Spaceflight News Info Structure](https://apis.io/json-structure/spaceflight-news/spaceflight-news-info-structure/)
- [Spaceflight News Launch Structure](https://apis.io/json-structure/spaceflight-news/spaceflight-news-launch-structure/)
- [Spaceflight News Paginated Article List Structure](https://apis.io/json-structure/spaceflight-news/spaceflight-news-paginated-article-list-structure/)
- [Spaceflight News Paginated Blog List Structure](https://apis.io/json-structure/spaceflight-news/spaceflight-news-paginated-blog-list-structure/)
- [Spaceflight News Paginated Report List Structure](https://apis.io/json-structure/spaceflight-news/spaceflight-news-paginated-report-list-structure/)
- [Spaceflight News Report Structure](https://apis.io/json-structure/spaceflight-news/spaceflight-news-report-structure/)
- [Spaceflight News Socials Structure](https://apis.io/json-structure/spaceflight-news/spaceflight-news-socials-structure/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Spaceflight News Context](https://apis.io/jsonld/spaceflight-news/spaceflight-news-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Spaceflight News Vocabulary](https://apis.io/vocabularies/spaceflight-news/spaceflight-news-vocabulary/)

#### Examples (11)

Example requests and responses.

- [Spaceflight News Article Example](https://apis.io/examples/spaceflight-news/spaceflight-news-article-example/)
- [Spaceflight News Author Example](https://apis.io/examples/spaceflight-news/spaceflight-news-author-example/)
- [Spaceflight News Blog Example](https://apis.io/examples/spaceflight-news/spaceflight-news-blog-example/)
- [Spaceflight News Event Example](https://apis.io/examples/spaceflight-news/spaceflight-news-event-example/)
- [Spaceflight News Info Example](https://apis.io/examples/spaceflight-news/spaceflight-news-info-example/)
- [Spaceflight News Launch Example](https://apis.io/examples/spaceflight-news/spaceflight-news-launch-example/)
- [Spaceflight News Paginated Article List Example](https://apis.io/examples/spaceflight-news/spaceflight-news-paginated-article-list-example/)
- [Spaceflight News Paginated Blog List Example](https://apis.io/examples/spaceflight-news/spaceflight-news-paginated-blog-list-example/)
- [Spaceflight News Paginated Report List Example](https://apis.io/examples/spaceflight-news/spaceflight-news-paginated-report-list-example/)
- [Spaceflight News Report Example](https://apis.io/examples/spaceflight-news/spaceflight-news-report-example/)
- [Spaceflight News Socials Example](https://apis.io/examples/spaceflight-news/spaceflight-news-socials-example/)

#### Collections (5)

Postman and Open Collection request collections.

- [Spaceflight News API](https://apis.io/collections/spaceflight-news/open-spaceflight-news/)
- [Spaceflight News Articles API](https://apis.io/collections/spaceflight-news/open-spaceflight-news-articles-api/)
- [Spaceflight News Articles Blogs API](https://apis.io/collections/spaceflight-news/open-spaceflight-news-blogs-api/)
- [Spaceflight News Articles Info API](https://apis.io/collections/spaceflight-news/open-spaceflight-news-info-api/)
- [Spaceflight News Articles Reports API](https://apis.io/collections/spaceflight-news/open-spaceflight-news-reports-api/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [Spaceflight News — jsonschema rules](https://apis.io/rules/spaceflight-news/spaceflight-news-jsonschema-spectral-rules/)
- [Spaceflight News API Rules](https://apis.io/rules/spaceflight-news/spaceflight-news-rules/)

#### Security (1)

Authentication, trust centre, and vulnerability disclosure.

- [Spaceflight News Domain Security](https://apis.io/security/spaceflight-news/spaceflight-news-domain-security/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://spaceflightnewsapi.net)
- [Documentation](https://api.spaceflightnewsapi.net/v4/docs/)
- [API reference](https://api.spaceflightnewsapi.net/v4/docs)
- [Changelog](https://github.com/TheSpaceDevs/spaceflightnewsapi/releases)
- [Blog](https://www.spaceflightnewsapi.net/blog)
- [GitHub](https://github.com/TheSpaceDevs)

## API Evangelist rating

**Kin Score 22.7** — emerging · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 71.4 |
| Contract quality | 25.3 |
| Contract governance | 27.3 |
| Operational transparency | 28.6 |
| Developer ergonomics | 14.3 |
| Access clarity | 0.0 |

**Agent readiness 27.1** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | na |
| MCP Server | — |
| Auth Clarity | — |
| Idempotency | na |
| Error Semantics | — |
| OpenAPI Examples | verified |
| Rate Limit Signal | — |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | na |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | paginated |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 10.8** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/spaceflight-news/](https://apis.io/providers/spaceflight-news/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Spaceflight News: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/spaceflight-news/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
