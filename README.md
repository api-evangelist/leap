# Leap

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

Leap is a San Francisco-based energy software company that lets technology brands build and scale virtual power plants (VPPs). Its platform aggregates distributed energy resources — residential and commercial battery storage, smart thermostats and heat pumps, and EV charging — and gives them a single point of integration into wholesale electricity markets and utility grid-service programs across CAISO, NYISO and other regions. Leap exposes a universal REST API covering meter onboarding and bulk creation, utility data authorization (Leap Connect), enrollment and participation management, market nominations and bidding, real-time dispatch delivery over webhooks or polling, event performance and interval data, and revenue settlement reporting. Partners authenticate with environment-scoped bearer API keys against separate staging and production hosts, and Leap publishes OpenAPI definitions, a dated changelog, an llms.txt index and a public status page.

**Areas:** Company · Energy · Electricity · Virtual Power Plant · Demand Response · Distributed Energy Resources · Grid Services · Energy Markets · Battery Storage · EV Charging · Smart Buildings · Metering

## Leap on APIs.io

Everything profiled for Leap is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/leap/](https://apis.io/providers/leap/)** — or go straight to one of the APIs or properties below.

### APIs (11)

- [Leap create meters API](https://apis.io/apis/leap/leap-create-meters-api/) — The create meters API from Leap — 4 operation(s) for create meters.
- [Leap Group Dispatches API](https://apis.io/apis/leap/leap-group-dispatches-api/) — Endpoints for group dispatches
- [Leap Meter Details API](https://apis.io/apis/leap/leap-meter-details-api/) — The Meter Details API from Leap — 2 operation(s) for meter details.
- [Leap Meter Dispatches API](https://apis.io/apis/leap/leap-meter-dispatches-api/) — Endpoints for meter dispatches
- [Leap meter enrollment API](https://apis.io/apis/leap/leap-meter-enrollment-api/) — The meter enrollment API from Leap — 2 operation(s) for meter enrollment.
- [Leap Nominations API](https://apis.io/apis/leap/leap-nominations-api/) — The nominations API from Leap — 5 operation(s) for nominations.
- [Leap Performance API](https://apis.io/apis/leap/leap-performance-api/) — The performance API from Leap — 1 operation(s) for performance.
- [Leap provisional assets API](https://apis.io/apis/leap/leap-provisional-assets-api/) — The provisional assets API from Leap — 2 operation(s) for provisional assets.
- [Leap Revenue API](https://apis.io/apis/leap/leap-revenue-api/) — The revenue API from Leap — 8 operation(s) for revenue.
- [Leap Webhooks API](https://apis.io/apis/leap/leap-webhooks-api/) — The webhooks API from Leap — 3 operation(s) for webhooks.
- [Leap Interval Data Upload API](https://apis.io/apis/leap/leap-interval-data-upload-api/) — The interval_data_upload API from Leap — 6 operation(s) for interval_data_upload.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (2)

Event-driven and webhook contracts.

- [Leap Webhook Events](https://apis.io/asyncapis/leap/leap-events-asyncapi/)
- [Leap Webhooks](https://apis.io/asyncapis/leap/leap-webhooks/)

#### Event channels (4)

Individual events and webhooks the provider emits.

- [group-level dispatch webhook URL](https://apis.io/channels/leap/group-level-dispatch-webhook-url/)
- [partner receiver_url](https://apis.io/channels/leap/leap-webhook-events-partner-receiver-url/)
- [meter-level dispatch webhook URL](https://apis.io/channels/leap/meter-level-dispatch-webhook-url/)
- [partner receiver_url](https://apis.io/channels/leap/partner-receiver-url/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [leap](https://apis.io/servers/leap/leap/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Leap Agentic Access](https://apis.io/agentic-access/leap/leap-agentic-access/)

#### JSON Schema (47)

The data models the API reads and writes.

- [CommunicationTestMeterDispatchRequest](https://apis.io/schemas/leap/leap-communication-test-meter-dispatch-request/)
- [CommunicationTestMeterDispatchResponse](https://apis.io/schemas/leap/leap-communication-test-meter-dispatch-response/)
- [CreateAssetRequest](https://apis.io/schemas/leap/leap-create-asset-request/)
- [CreateMeterBatchJobRequest](https://apis.io/schemas/leap/leap-create-meter-batch-job-request/)
- [GetIntervalDataFilePreviewResponse](https://apis.io/schemas/leap/leap-get-interval-data-file-preview-response/)
- [getMeterNominationSuggestions_200_response_suggestions_inner](https://apis.io/schemas/leap/leap-get-meter-nomination-suggestions-200-response-suggestions-inner/)
- [GetUploadIngestionErrorsResponse](https://apis.io/schemas/leap/leap-get-upload-ingestion-errors-response/)
- [GetUploadsResponse](https://apis.io/schemas/leap/leap-get-uploads-response/)
- [IngestionResponse](https://apis.io/schemas/leap/leap-ingestion-response/)
- [JobAndAssets](https://apis.io/schemas/leap/leap-job-and-assets/)
- [ListMeterDetailsResponse](https://apis.io/schemas/leap/leap-list-meter-details-response/)
- [ListProvisionalAssetsFiltersResponse](https://apis.io/schemas/leap/leap-list-provisional-assets-filters-response/)
- [ListProvisionalAssetsResponse](https://apis.io/schemas/leap/leap-list-provisional-assets-response/)
- [MeterDetailsResponse](https://apis.io/schemas/leap/leap-meter-details-response/)
- [MeterEnrollmentResponse](https://apis.io/schemas/leap/leap-meter-enrollment-response/)
- [MeterFilterRequest](https://apis.io/schemas/leap/leap-meter-filter-request/)
- [MeterJobFiltersResponse](https://apis.io/schemas/leap/leap-meter-job-filters-response/)
- [MonthlyUnresponsiveMetersRequest](https://apis.io/schemas/leap/leap-monthly-unresponsive-meters-request/)
- [MonthlyUnresponsiveMetersResponse](https://apis.io/schemas/leap/leap-monthly-unresponsive-meters-response/)
- [PagedJobs](https://apis.io/schemas/leap/leap-paged-jobs/)
- [PeriodicMarketGroupAggregationResponse](https://apis.io/schemas/leap/leap-periodic-market-group-aggregation-response/)
- [PeriodicMeterAggregationResponse](https://apis.io/schemas/leap/leap-periodic-meter-aggregation-response/)
- [PeriodicReportResponse](https://apis.io/schemas/leap/leap-periodic-report-response/)
- [PeriodicSearchAggregationRequest](https://apis.io/schemas/leap/leap-periodic-search-aggregation-request/)
- [PeriodicUtilityAggregationResponse](https://apis.io/schemas/leap/leap-periodic-utility-aggregation-response/)
- …and 22 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Leap Context](https://apis.io/jsonld/leap/leap-context/)

#### Collections (10)

Postman and Open Collection request collections.

- [create meters API](https://apis.io/collections/leap/open-leap-create-meters-api/)
- [create meters group-dispatches API](https://apis.io/collections/leap/open-leap-group-dispatches-api/)
- [create meters Meter Details API](https://apis.io/collections/leap/open-leap-meter-details-api/)
- [create meters meter-dispatches API](https://apis.io/collections/leap/open-leap-meter-dispatches-api/)
- [create meters meter enrollment API](https://apis.io/collections/leap/open-leap-meter-enrollment-api/)
- [create meters nominations API](https://apis.io/collections/leap/open-leap-nominations-api/)
- [create meters performance API](https://apis.io/collections/leap/open-leap-performance-api/)
- [create meters provisional assets API](https://apis.io/collections/leap/open-leap-provisional-assets-api/)
- [create meters revenue API](https://apis.io/collections/leap/open-leap-revenue-api/)
- [create meters webhooks API](https://apis.io/collections/leap/open-leap-webhooks-api/)

#### Overlays (7)

OpenAPI overlays, including conversational phrasing for each operation.

- [Leap Create Meters Overlay](https://apis.io/overlays/leap/leap-create-meters-overlay/)
- [Leap Dispatching Overlay](https://apis.io/overlays/leap/leap-dispatching-overlay/)
- [Leap Enrollments Overlay](https://apis.io/overlays/leap/leap-enrollments-overlay/)
- [Leap Meters Overlay](https://apis.io/overlays/leap/leap-meters-overlay/)
- [Leap Nominations Overlay](https://apis.io/overlays/leap/leap-nominations-overlay/)
- [Leap Settlement Overlay](https://apis.io/overlays/leap/leap-settlement-overlay/)
- [Leap Webhooks Overlay](https://apis.io/overlays/leap/leap-webhooks-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Leap API Rules](https://apis.io/rules/leap/leap-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Leap Authentication](https://apis.io/security/leap/leap-authentication/)
- [Leap Domain Security](https://apis.io/security/leap/leap-domain-security/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.leap.energy/)
- [Documentation](https://developer.leap.energy/docs/home)
- [Getting started](https://developer.leap.energy/docs/getting-started)
- [API reference](https://developer.leap.energy/reference/)
- [Sign up](https://partner.leap.energy/)
- [Support](https://support.leap.energy/support/solutions)
- [Blog](https://www.leap.energy/blog)
- [Terms of service](https://www.leap.energy/terms-of-service)
- [Privacy policy](https://www.leap.energy/privacy-policy)
- [Status](https://status.leap.energy/)

## API Evangelist rating

**Kin Score 51.9** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 78.6 |
| Contract quality | 66.3 |
| Contract governance | 18.2 |
| Operational transparency | 40.5 |
| Developer ergonomics | 58.9 |
| Access clarity | 31.9 |

**Agent readiness 30.8** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | — |
| Event Surface Described | verified |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | yes |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 15.6** — Energy & Utilities

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/leap/](https://apis.io/providers/leap/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Leap: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/leap/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
