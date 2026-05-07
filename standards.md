# Standards & API Reference

> Project: Agency Profitability Tracker · Generated: 2026-05-03

## Industry Standards & Specifications

### ISO Standards

#### ISO 21500:2021 — Project, programme and portfolio management — Context and concepts
- **URL:** [https://www.iso.org/standard/75704.html](https://www.iso.org/standard/75704.html)
- **Relevance:** Foundational project management standard defining process groups (Initiating, Planning, Implementing, Controlling, Closing) and knowledge areas including Cost and Resource Management, critical for profitability tracking and resource allocation frameworks.

#### ISO 10006:2017 — Quality management systems — Guidelines for quality management in projects
- **URL:** [https://www.iso.org/standard/50003.html](https://www.iso.org/standard/50003.html)
- **Relevance:** Establishes quality management practices in project delivery, relevant to service agencies ensuring project excellence and margin protection.

#### ISO 9001:2015 — Quality management systems — Requirements
- **URL:** [https://www.iso.org/standard/62085.html](https://www.iso.org/standard/62085.html)
- **Relevance:** Globally recognized QMS standard applicable to professional services organizations, supporting consistent delivery processes and operational efficiency improvements.

#### ISO 31000:2018 — Risk management — Guidelines
- **URL:** [https://www.iso.org/standard/65694.html](https://www.iso.org/standard/65694.html)
- **Relevance:** Provides risk management framework (principles, framework, process) applicable to project profitability management, cost overruns, and resource allocation risks.

### Accounting & Financial Standards

#### ASC 606 (FASB) / IFRS 15 (IASB) — Revenue from Contracts with Customers
- **URLs:** 
  - ASC 606: [https://storage.fasb.org/ASU%202014-09_Section%20A.pdf](https://storage.fasb.org/ASU%202014-09_Section%20A.pdf)
  - IFRS 15: Referenced in [https://www.certinia.com/resources/industry-101/complying-with-asc-606-and-ifrs-15/](https://www.certinia.com/resources/industry-101/complying-with-asc-606-and-ifrs-15/)
- **Relevance:** Critical for professional services organizations; defines 5-step revenue recognition model (identify contract, separate performance obligations, determine transaction price, allocate price, recognize revenue) essential for accurate project profitability and margin reporting.

#### GAAP (Generally Accepted Accounting Principles)
- **Relevance:** U.S. accounting framework for financial reporting, establishes cost accounting principles and expense allocation methodologies used in agency profitability calculations.

### Project Management & Service Delivery Standards

#### PMBOK (Project Management Body of Knowledge) — Seventh Edition
- **URL:** [https://www.pmi.org/standards/pmbok](https://www.pmi.org/standards/pmbok)
- **Relevance:** De facto global standard for project management recognized by ANSI/PMI. Defines 49 processes across 5 process groups and 10 knowledge areas, including Cost Management and Resource Management, directly applicable to professional services project delivery and profitability tracking.

#### APM Body of Knowledge & Competence Framework
- **URL:** [https://www.apm.org.uk/](https://www.apm.org.uk/)
- **Relevance:** Complementary to PMBOK, emphasizes competencies for project professionals and includes frameworks for resource management and project delivery in service organizations.

### Data Model & API Specifications

#### OpenAPI Specification v3.1.x
- **URL:** [https://spec.openapis.org/oas/v3.1.1.html](https://spec.openapis.org/oas/v3.1.1.html)
- **Relevance:** Industry standard for defining REST APIs, enables integration with third-party accounting, CRM, and ERP systems. Version 3.1 includes full JSON Schema compatibility for robust data modeling.

#### JSON Schema (Draft 2020-12)
- **URL:** [https://json-schema.org/](https://json-schema.org/)
- **Relevance:** Standard for describing and validating JSON data structures; used in OpenAPI 3.1 for defining project, resource, and financial data models with built-in validation.

#### GraphQL Specification
- **URL:** [https://spec.graphql.org/](https://spec.graphql.org/)
- **Relevance:** Query language and runtime for APIs providing flexible data retrieval patterns; increasingly used for dashboard and reporting integrations in business software.

#### SOAP v1.2 (Simple Object Access Protocol)
- **URL:** [https://www.w3.org/TR/soap12-part1/](https://www.w3.org/TR/soap12-part1/)
- **Relevance:** W3C standard for enterprise integrations; used by legacy ERP systems (SAP NetSuite, etc.) for service-oriented architecture and XML-based data exchange.

### Web & API Standards

#### RFC 7231 — Hypertext Transfer Protocol (HTTP/1.1): Semantics and Content
- **URL:** [https://datatracker.ietf.org/doc/html/rfc7231](https://datatracker.ietf.org/doc/html/rfc7231)
- **Relevance:** IETF standard defining HTTP methods, status codes, and content negotiation; foundational for all REST API design and integration patterns.

#### RFC 9110 — HTTP Semantics (Successor to RFC 7231)
- **URL:** [https://datatracker.ietf.org/doc/html/rfc9110](https://datatracker.ietf.org/doc/html/rfc9110)
- **Relevance:** Current HTTP semantics standard superseding RFC 7231, defines request/response semantics and content types used in modern API integrations.

#### RFC 3902 — The "application/soap+xml" Media Type
- **URL:** [https://datatracker.ietf.org/doc/html/rfc3902](https://datatracker.ietf.org/doc/html/rfc3902)
- **Relevance:** IETF standard for SOAP media type specification, relevant for enterprise system integrations.

---

## Similar Products — Developer Documentation & APIs

### Kantata (Kimble PSA)
- **Description:** Leading Professional Services Automation (PSA) platform for project management, resource management, and profitability tracking. Reported to improve project margin by 6.1% and billable utilization by 8.2%.
- **API Documentation:** [https://developer.kantata.com/](https://developer.kantata.com/)
- **SDKs/Libraries:** Available through Kantata OX API (details available in developer portal)
- **Developer Guide:** Accessible via Kantata Developer Portal
- **Standards:** REST/JSON
- **Authentication:** API Key / OAuth (per documentation)

### Productive.io
- **Description:** Project management and profitability software designed for service delivery teams, supporting time tracking, project scoping, and resource allocation.
- **API Documentation:** [https://developer.productive.io/reference](https://developer.productive.io/reference)
- **SDKs/Libraries:** JSON:API compliant; Python client available ([https://github.com/BenEdgeContra/productive-client](https://github.com/BenEdgeContra/productive-client))
- **Developer Guide:** [https://developer.productive.io/](https://developer.productive.io/)
- **Standards:** REST/JSON:API specification
- **Authentication:** X-Auth-Token header (API token-based)

### Accelo
- **Description:** Business management platform for professional services with APIs for invoicing, project tracking, and CRM integration.
- **API Documentation:** [https://api.accelo.com/docs/](https://api.accelo.com/docs/)
- **SDKs/Libraries:** REST API with support for JSON, XML, and YAML response formats
- **Developer Guide:** [https://help.accelo.com/apis/](https://help.accelo.com/apis/)
- **Standards:** REST, supports JSON/XML/YAML payloads
- **Authentication:** OAuth 2.0 with service accounts and user grants

### BigTime
- **Description:** AI-powered project and resource management platform for professional services firms, featuring time tracking, invoicing, and project delivery dashboards.
- **API Documentation:** [https://iq.bigtime.net/BigtimeData/api/v2/Help/Overview](https://iq.bigtime.net/BigtimeData/api/v2/Help/Overview)
- **SDKs/Libraries:** REST API with JSON and XML support
- **Developer Guide:** [https://kb.bigtime.net/bigtime-configuration/integration-guide/getting-started-with-bigtimes-api/](https://kb.bigtime.net/bigtime-configuration/integration-guide/getting-started-with-bigtimes-api/)
- **Standards:** REST (JSON/XML)
- **Authentication:** API ticket-based sessions; rate limited to 30 calls/minute

### QuickBooks Online
- **Description:** Cloud-based accounting software providing comprehensive financial management, invoice tracking, and expense reporting for businesses.
- **API Documentation:** [https://developer.intuit.com/app/developer/qbo/docs/develop](https://developer.intuit.com/app/developer/qbo/docs/develop)
- **SDKs/Libraries:** Official SDKs for PHP, JavaScript, Python, Java ([https://github.com/intuit](https://github.com/intuit))
- **Developer Guide:** [https://developer.intuit.com/app/developer/qbo/docs/develop/authentication-and-authorization](https://developer.intuit.com/app/developer/qbo/docs/develop/authentication-and-authorization)
- **Standards:** REST/JSON
- **Authentication:** OAuth 2.0 Authorization Code Flow with refresh token management (refresh tokens valid for 101 days)

### Xero
- **Description:** Cloud-based accounting software supporting multi-currency invoicing, expense tracking, and financial reporting with native APIs for business integration.
- **API Documentation:** [https://developer.xero.com/documentation/api/accounting/overview](https://developer.xero.com/documentation/api/accounting/overview)
- **SDKs/Libraries:** Official SDKs for Python, JavaScript, C#, Java; maintained at [https://github.com/XeroAPI](https://github.com/XeroAPI)
- **Developer Guide:** [https://developer.xero.com/documentation/guides/oauth2/overview/](https://developer.xero.com/documentation/guides/oauth2/overview/)
- **Standards:** REST/JSON
- **Authentication:** OAuth 2.0 (OAuth 1.0a deprecated); requires registered application for client credentials

### NetSuite (Oracle)
- **Description:** Enterprise ERP system for financial management, project accounting, and resource planning; industry-leading for large professional services organizations.
- **API Documentation:** Via account-specific REST API browser at `https://{accountId}.suitetalk.api.netsuite.com/rest/platform/v1/metadata-catalog`
- **SDKs/Libraries:** REST and SOAP/SuiteScript interfaces; available at [https://docs.oracle.com/en/cloud/saas/netsuite/](https://docs.oracle.com/en/cloud/saas/netsuite/)
- **Developer Guide:** [https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_157780312610.html](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_157780312610.html)
- **Standards:** REST/JSON, SOAP/XML (SuiteScript)
- **Authentication:** OAuth 2.0 (REST) and Token-Based Authentication (TBA); machine-to-machine via OAuth 2.0 Client Credentials flow

### Jira Cloud
- **Description:** Issue and project tracking system widely used for software development and service delivery teams; extensible through APIs for custom workflows and integrations.
- **API Documentation:** [https://developer.atlassian.com/cloud/jira/platform/rest/v3/](https://developer.atlassian.com/cloud/jira/platform/rest/v3/)
- **SDKs/Libraries:** REST API with JSON responses; community SDKs available on [https://github.com/atlassian](https://github.com/atlassian)
- **Developer Guide:** [https://developer.atlassian.com/server/jira/platform/jira-rest-api-examples/](https://developer.atlassian.com/server/jira/platform/jira-rest-api-examples/)
- **Standards:** REST/JSON
- **Authentication:** OAuth 2.0, API tokens, and personal access tokens

### Teamwork.com
- **Description:** Project collaboration and management platform for agencies and professional services teams, supporting task management, time tracking, and client collaboration.
- **API Documentation:** [https://apidocs.teamwork.com/](https://apidocs.teamwork.com/)
- **SDKs/Libraries:** REST API with support for multiple versions (V1 legacy, V2, V3 with JSON:API)
- **Developer Guide:** [https://apidocs.teamwork.com/docs/teamwork](https://apidocs.teamwork.com/docs/teamwork)
- **Standards:** REST/JSON with JSON:API support in v3
- **Authentication:** Token-based API authentication

### Harvest
- **Description:** Time tracking and invoicing software for agencies and service firms, providing time entry management, invoice generation, and reporting capabilities.
- **API Documentation:** [https://help.getharvest.com/api-v2/](https://help.getharvest.com/api-v2/)
- **SDKs/Libraries:** REST API with JSON support; community implementations available
- **Developer Guide:** API covers time entries, invoices, clients, projects, tasks, expenses, and reporting endpoints
- **Standards:** REST/JSON
- **Authentication:** OAuth 2.0 and API token authentication

### Toggl Track
- **Description:** Time tracking and reporting platform enabling real-time visibility into resource allocation and utilization; includes reporting and integration APIs.
- **API Documentation:** [https://developers.track.toggl.com/docs/](https://developers.track.toggl.com/docs/)
- **SDKs/Libraries:** REST API with JSON request/response; endpoint-specific authentication via API token
- **Developer Guide:** Coverage includes time entries, reports, projects, workspaces, and webhooks
- **Standards:** REST/JSON
- **Authentication:** API token per user (retrievable from profile); implements leaky bucket rate limiting (safe window: 1 request/second)

### Scoro
- **Description:** Comprehensive PSA platform for project, resource, and financial management; includes CRM, invoicing, and profitability analytics for service organizations.
- **API Documentation:** [https://api.scoro.com/api/v2](https://api.scoro.com/api/v2)
- **SDKs/Libraries:** REST API with JSON payload structure
- **Developer Guide:** Available in English at API endpoint; contact support for access details
- **Standards:** REST/JSON
- **Authentication:** Site-specific API key (password-protected); multiple keys available per environment

### Float
- **Description:** Resource management and scheduling software for service teams, providing project planning, resource allocation, and utilization tracking.
- **API Documentation:** [https://developer.float.com/](https://developer.float.com/)
- **SDKs/Libraries:** REST API with support for JSON and XML response formats; root URL `https://api.float.com/v3`
- **Developer Guide:** Covers authentication, response formats, rate limiting, and endpoints for projects, allocations, and time logging
- **Standards:** REST with JSON/XML support
- **Authentication:** Bearer token authentication (obtainable from Account Settings > Integrations)

### Tempo (Jira Time Tracking)
- **Description:** Time tracking and timesheets plugin for Jira, providing hour-level tracking, project cost accounting, and reporting for Jira-integrated teams.
- **API Documentation:** [https://apidocs.tempo.io/](https://apidocs.tempo.io/)
- **SDKs/Libraries:** REST API; Python client available ([https://github.com/stanislavulrych/tempo-api-python-client](https://github.com/stanislavulrych/tempo-api-python-client))
- **Developer Guide:** [https://www.tempo.io/server-api-documentation](https://www.tempo.io/server-api-documentation)
- **Standards:** REST/JSON
- **Authentication:** API token-based authentication

---

## Notes

### Gaps & Observations

1. **Revenue Recognition Complexity:** Most PSA/agency tools handle ASC 606 / IFRS 15 compliance differently. Any integration with accounting systems must account for varying revenue recognition policies (percentage-of-completion, milestone-based, etc.).

2. **Cost Accounting Standards:** While GAAP and IFRS define high-level principles, actual cost allocation methods (fully-loaded rates, direct cost pooling, overhead absorption) vary significantly across firms. The Agency Profitability Tracker should support configurable cost models rather than enforce a single standard.

3. **Emerging Standards:**
   - **SOC 2 Compliance:** Not a technical standard but increasingly required for data security in service organizations
   - **API Rate Limiting Standards:** Practices vary widely (Toggl: 1 req/sec; BigTime: 30 req/min). No universal IETF/W3C standard exists; vendors implement custom schemes.

4. **Integration Patterns:** 
   - Most modern PSA platforms prefer REST/JSON with OAuth 2.0
   - Legacy ERP systems (NetSuite, SAP) still support SOAP for backward compatibility
   - Webhook support and real-time event APIs are increasingly expected but not yet standardized

5. **Data Model Standards:** No single industry-standard data model exists for "agency profitability." PMBOK and ISO 21500 provide conceptual frameworks, but actual implementations in tools like Kantata, Productive, and Scoro differ significantly in:
   - Project hierarchies (Portfolio → Program → Project → Task structures vary)
   - Resource definitions (roles, rates, utilization calculation methods)
   - Cost tracking (labor, overhead, materials allocation)
   
   Integration designs should use adapter patterns to normalize data across heterogeneous sources.

6. **API Maturity:** Most PSA vendors' APIs have reached v2+ stability; breaking changes are rare but documentation quality varies. Prefer vendors with public API versioning strategies and deprecation policies.

---

**Sources compiled from:**
- [ISO Organization](https://www.iso.org/)
- [FASB ASC 606](https://storage.fasb.org/ASU%202014-09_Section%20A.pdf)
- [IFRS 15 Resources](https://www.certinia.com/resources/industry-101/complying-with-asc-606-and-ifrs-15/)
- [PMI PMBOK Guide](https://www.pmi.org/standards/pmbok)
- [OpenAPI Specification](https://spec.openapis.org/)
- [RFC 7231 HTTP Semantics](https://datatracker.ietf.org/doc/html/rfc7231)
- [W3C SOAP Specification](https://www.w3.org/TR/soap12-part1/)
- Vendor documentation from Kantata, Productive, Accelo, BigTime, QuickBooks, Xero, NetSuite, Jira, Teamwork, Harvest, Toggl, Scoro, Float, and Tempo developer portals
