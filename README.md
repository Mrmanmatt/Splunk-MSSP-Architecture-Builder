# Splunk MSSP Architecture Explorer

**Current release: v19**  
**Content last updated:** 4 December 2026  
**Splunk documentation links last checked:** 18 November 2026

Live application: https://mrmanmatt.github.io/Splunk-MSSP-Architecture-Builder/

## What is this?

The Splunk MSSP Architecture Explorer is a browser-based discussion and visualisation tool for exploring how a Managed Security Service Provider (MSSP) could deliver a Splunk Enterprise Security service to multiple customers.

It helps a partner explore an operating model, see a representative architecture, understand the implications of different choices, and prepare questions for a Splunk solutions architect.

The tool follows a simple conversation:

1. **Explore** – choose a common deployment pattern and operating model.
2. **Visualise** – see the resulting architecture and how its components relate.
3. **Discuss** – review design considerations, licensing questions, indicative infrastructure and points requiring validation.

Splunk Enterprise Security (ES) is treated as the foundation of every design.

> **Important:** This is a discussion and visualisation aid. It does not produce a validated, endorsed or production-ready Splunk architecture, bill of materials, capacity plan or licensing determination. Topologies, counts and notes are illustrative. Production designs require full requirements scoping and review by a qualified Splunk solutions architect, with current Splunk guidance and commercial terms confirmed.

## What's new in v19

Version 19 brings the tool further towards a partner-facing architecture conversation. It combines a simplified overview with a more detailed technical view, makes the multi-client ES considerations more explicit, and adds a route to explore the Splunk Operator for Kubernetes (SOK) model.

Key v19 capabilities include:

- A simplified **Overview** diagram for explaining the service without exposing every technical component.
- A **Technical detail** diagram with selectable components, indicative infrastructure and optional trust-boundary markers.
- Four common architecture presets, plus a custom configuration workflow.
- A guided **Trace an alert** walkthrough, including step-by-step highlighting and auto-play.
- A dedicated multi-client ES briefing explaining technical and commercial considerations.
- A **Rebuild on SOK** alternative that changes the model to one Splunk/ES instance per customer on shared Kubernetes hardware.
- A licensing explainer for named single-client and multi-client arrangements.
- An indicative infrastructure footprint, with CSV export.
- Architecture comparison and a partner discussion summary.
- Print/PDF and SVG exports, shareable configuration URLs, and light/dark themes.

## Getting started

Open the [live application](https://mrmanmatt.github.io/Splunk-MSSP-Architecture-Builder/).

The application opens in a simplified presentation view. The common deployment buttons provide a quick starting point; select **Customise design** to reveal the configuration controls.

The first-use notice explains the tool's discussion-only status. Read it before continuing.

### Common deployment presets

The application includes four starting points:

| Preset | What it represents |
|---|---|
| **Dedicated stacks** | Each customer has a separate Splunk deployment and its own infrastructure, data and access boundary. |
| **Multi-client platform** | One shared MSSP-managed platform serves multiple customers, with logical data separation and no direct customer platform access in the model. |
| **Hybrid: dashboards** | A shared platform provides customer dashboards and reports, alongside dedicated stacks for other customers. |
| **Hybrid: search access** | A shared platform provides a dedicated, RBAC-restricted search head per customer, alongside dedicated stacks for other customers. |

These are discussion patterns, not prescribed or validated architectures.

## Configuration options

The custom design controls are grouped around the main decisions.

### 1. Architecture pattern

Choose between:

- **Dedicated** – each customer has its own isolated Splunk stack.
- **Multi-client** – one shared MSSP platform serves all customers; the model does not provide direct customer access.
- **Hybrid: dashboards** – shared platform customers receive pre-built dashboards and reports only, while some customers use dedicated stacks.
- **Hybrid: search access** – shared platform customers receive a dedicated, RBAC-restricted search head limited to their own data, while some customers use dedicated stacks.

### 2. SOC single view

Choose how the MSSP SOC works across customer environments:

- **Mothership App for Splunk** – scheduled pulls bring information from customer stacks into a central SOC view.
- **ITSM tool** – alerts are sent to a ticketing system, such as ServiceNow, for ownership, SLAs and hand-offs.
- **Both** – Mothership is used for investigation and the ITSM platform for ticket workflow.
- **MSP hub with federated search** – a separate hub searches across customer stacks using federated search.
- **Federated search hub plus ITSM** – combines the hub and ticketing model.

The tool includes contextual notes about the operating implications of these choices. It also flags that Mothership supportability and service-account arrangements must be confirmed with Splunk.

### 3. Hosting

The shared MSSP platform can be modelled as running on:

- On-premises infrastructure.
- Self-managed public cloud.
- Splunk Cloud Platform (SaaS).

For dedicated customer stacks, the hosting options can be selected independently and in combination:

- Splunk Cloud Platform.
- On-premises.
- Self-hosted cloud.

The diagram samples the selected hosting types; it does not generate a separate diagram for every customer.

### 4. Availability and search tier

For a self-managed shared platform, configure:

- **Availability:** single copy of data, replicated data for indexer resilience, or multi-site copies for site resilience.
- **Search tier:** single search head, search head cluster (SHC), or stretched SHC across sites where the selected availability model permits it.

The tool explains replication factor and search factor in plain language and describes the indicative topology represented by its topology code.

### Advanced options

Additional controls include:

- Virtualised hosts for the shared platform.
- A heavy forwarder tier in front of the shared platform.
- Standalone Splunk SOAR for the SOC.
- Dedicated customer stack size: single instance or clustered.
- Enterprise Security edition for dedicated stacks.
- Standalone Splunk SOAR beside dedicated stacks.

Options are shown or hidden according to the selected architecture pattern where they are not relevant.

## Architecture views

### Overview

The overview is intended for partner and customer conversations. It presents the major service building blocks without the full technical inventory.

Components can be selected to open an explanation covering:

- What the component does.
- Why it matters to the service.
- Its role in the selected design.

### Technical detail

The technical view exposes more of the underlying topology, including relevant search, indexing, ES, SOAR, management and forwarding components.

Selecting a component opens a detail panel with:

- What it does.
- Why it matters.
- Its role in the current design.
- Sizing considerations.
- Links to relevant Splunk documentation, where available.

The component detail content is explanatory. It is not a sizing engine and does not calculate production capacity.

### Trust boundaries

In Technical detail, use **Show trust boundaries** to display the client network edge and the related trust-boundary discussion.

The tool can surface typical risks and control considerations for:

1. Client-to-platform data ingest.
2. Tenant separation on a shared platform.
3. SOC access or pulls into customer stacks.
4. Alerts leaving Splunk for an ITSM platform.
5. Splunk SOAR acting on customer assets.
6. Customer users accessing the shared platform.
7. Analyst access across customers.

Examples of controls include TLS, per-client credentials and tokens, index and role restrictions, least-privilege service accounts, access controls in the ITSM platform, separation of SOAR assets and credentials, approval steps, SSO, MFA and audit logging.

These are discussion prompts, not a security assessment or a complete threat model.

## Trace an alert

Select **Trace an alert through this design** to follow a representative security event through the selected architecture.

The walkthrough adapts to the design and can include:

1. An event originates in a customer environment.
2. A forwarder sends the data to the relevant dedicated stack or shared platform.
3. The data is indexed in the customer's index or stack.
4. Enterprise Security detects activity and raises a notable event.
5. Splunk SOAR automates the SOC's response, where configured.
6. The alert is surfaced through Mothership, the MSP hub, the ITSM tool, or the selected combination.
7. A SOC analyst reviews the alert and decides what action is required.
8. The response is handed to the customer or sent to customer-side SOAR, where configured.
9. Hybrid customer access models can show the customer viewing dashboards or searching their own data.

Use **Back**, **Next**, **Auto-play** and **Exit trace** to control the walkthrough. The relevant diagram components are highlighted as the trace progresses.

## Multi-client Enterprise Security briefing

When a shared or hybrid design is selected, the tool provides a dedicated multi-client briefing.

It highlights that multi-client ES has technical and commercial restrictions that must be discussed with Splunk before design or deployment. Topics include:

- ES edition and the stated position on ES Premier for multi-client environments.
- ES not being natively multi-tenant.
- The work involved in separating customer-specific ES content, such as data models, correlation searches, notable events, threat intelligence, identities and assets.
- Index design, role restrictions and customer access.
- Customer onboarding and offboarding.
- Per-customer ingest licensing and monitoring.
- Resilience for a shared service.
- Mothership supportability and service-account requirements.
- Splunk SOAR tenancy and pairing considerations.

The briefing includes questions to take to Splunk. Community discussions and older material are identified as informal or potentially out of date; current supportability must be confirmed directly with Splunk.

### Indicative customer placement

The tool's discussion guidance uses roughly **100 GB/day per customer** as an indicative point above which a customer should be considered for a dedicated stack. This is a planning assumption expressed in the tool, not a universal Splunk technical limit or a substitute for the applicable partner agreement.

## Rebuild on Splunk Operator for Kubernetes (SOK)

For shared or hybrid patterns, the tool offers a **Rebuild on SOK** alternative based on Splunk's MSP Blueprint for the Splunk Operator for Kubernetes.

The SOK model changes the deployment approach:

- Each customer gets their own Splunk deployment and ES instance.
- Each customer's deployment is placed in its own Kubernetes namespace.
- The Kubernetes node pool and underlying hardware are shared.
- SmartStore uses S3-compatible object storage.
- The Splunk Operator for Kubernetes manages the deployments.
- A GitOps/CI/CD pipeline and version control are part of the operating model.
- The SOC uses an MSP hub with federated search in standard mode rather than relying on the Mothership pull model.
- Splunk Cloud customer stacks remain unchanged; the SOK blueprint does not cover them.

The SOK view includes its own notes and indicative per-customer namespace footprint. The shared Kubernetes cluster itself is not sized by the tool. Resource requests and limits, bin-packing, node-pool capacity, object storage capacity and operational design require separate work.

The SOK alternative is a different tenancy model: hardware is shared, but Splunk and ES instances are not shared between customers.

## Licensing explainer

The **How do I license this?** tab provides a plain-language discussion of two broad licence arrangements:

- **Single-client (named) licence** – associated with a dedicated stack for one named customer.
- **Multi-client (multi-tenant) licence** – used by the MSP for a shared service, within the terms agreed with Splunk.

For each architecture pattern, the tool outlines potential advantages, disadvantages and points to confirm. It also raises questions about:

- Who holds the entitlement under the partner agreement.
- Usage limits, customer access and reporting.
- Whether capacity can be reassigned as customers join or leave.
- How licence arrangements differ between Splunk Cloud and self-managed deployments.
- What happens to the licence if a customer leaves.
- How customer growth triggers a move from shared to dedicated service.
- How licensing should be described in the customer service agreement.

Items marked **Ask Splunk** require confirmation with the Splunk partner team. Pricing and definitive commercial interpretation are not provided. The licensing content is a conversation aid, not licensing advice.

## Infrastructure footprint

The **Infrastructure footprint** tab produces an indicative component inventory based on the selected design.

It separates relevant items into groups such as:

- Shared MSSP infrastructure.
- Per-customer dedicated stack components.
- Per-customer SOK namespace components.
- Optional components.

The inventory can include indexers, search heads, SHC deployers, Cluster Managers, management components, heavy forwarders, Splunk SOAR, Kubernetes components, object storage and the Splunk Operator for Kubernetes.

Counts are illustrative minimums. Some entries deliberately show a count of zero where the component is not modelled as a host count or needs separate infrastructure sizing. Per-stack tables are intended to be multiplied by the MSSP's actual customer mix.

The footprint does **not** calculate:

- CPU or memory sizing.
- Storage capacity or retention.
- Ingest or search workload capacity.
- Network capacity.
- Cloud or hardware costs.
- Licensing quantities or prices.

A qualified Splunk solutions architect must size and validate the design. The inventory can be exported as CSV for further discussion.

## Compare architectures

The **Compare** tab places the current design alongside another approach.

Option B can be selected from the available comparison choices, including:

- The SOK version of the current design (or the original design when viewing SOK).
- A dedicated-stacks-on-SOK template.
- The common architecture presets.

The comparison includes the selected pattern, shared platform topology, indicative shared and per-customer component counts, customer separation, central operations, infrastructure overhead, flexibility, operational complexity, customer experience, operating model, hardware, Splunk/ES instance model, isolation and reasons to choose the approach.

The comparison is qualitative and intended to structure a conversation. It does not score, rank or recommend a design.

## Partner discussion summary

The **Summary** tab creates a meeting-oriented output covering:

- The selected architecture.
- The shared platform topology, where applicable.
- The role of Enterprise Security and the selected ES/SOAR arrangement.
- The SOC operating model.
- The customer access model.
- Key architecture considerations.
- Questions for a Splunk solutions architect.
- Assumptions and limitations.

The summary is a discussion record, not a validated architecture or bill of materials.

## Export and sharing

The Export menu provides:

- **Print / PDF** – opens the browser print workflow. The application recommends unticking “Headers and footers” for a cleaner printout.
- **Download SVG** – exports the current architecture diagram as an SVG file.
- **Download footprint CSV** – exports the indicative infrastructure inventory as CSV.

The application stores its current configuration in the URL hash. This allows a configured scenario to be bookmarked or shared by copying the page URL. The URL represents the selected controls; it does not save a separate project file or customer record.

## User interface and accessibility features

- Responsive page layout: the configuration and diagram move to a single-column layout at narrower viewport widths.
- The application opens in a simplified presentation mode; **Customise design** reveals the configuration panel.
- Overview and Technical detail modes.
- Light and dark themes, including system colour-scheme support.
- Component details can be opened by clicking a diagram component.
- Diagram components support keyboard focus and Enter/Space activation in the technical interaction flow.
- Alert trace controls support keyboard-operable buttons.
- The page uses safe-area spacing for devices with display cut-outs.

The diagram has a minimum rendered width and can scroll horizontally on smaller screens. Mobile and tablet use is possible, but the current release does not provide a separate, purpose-built mobile diagram or a native mobile application.

## Design principles and boundaries

The tool is deliberately aimed at a short partner discussion, not detailed technical discovery or production design.

Its guiding principles are:

- Keep ES central to the service proposition.
- Explain shared, dedicated and hybrid operating models in partner-friendly language.
- Show the service and data flow rather than attempting to model every customer.
- Use representative customer groups and indicative component counts.
- Make the operational and commercial questions visible early.
- Distinguish shared hardware from shared Splunk/ES instances in the SOK model.
- Encourage early involvement from Splunk for multi-client ES and other supportability questions.
- Keep detailed sizing, licensing confirmation and production architecture validation with the appropriate Splunk teams.

## Reference material

The application links to Splunk material from within component detail panels and the design notes. The current source includes references to:

- [Splunk Validated Architectures – indexing and search](https://help.splunk.com/en/data-management/splunk-validated-architectures/splunk-platform-indexing-and-search)
- [Mothership App for Splunk](https://splunkbase.splunk.com/app/4646)
- [Pair Splunk Enterprise Security with Splunk SOAR](https://help.splunk.com/en/splunk-enterprise-security-8/administer/8.1/configuration-and-settings/pair-splunk-enterprise-security-with-splunk-soar)
- [Splunk MSP Blueprint for SOK](https://www.splunk.com/en_us/resources/splunk-msp-blueprint-sok.html)
- [Splunk Operator for Kubernetes](https://github.com/splunk/splunk-operator)

Additional links are available in the component detail panels for indexers, search heads, Enterprise Security, SOAR, forwarders and management components.

Documentation URLs and product guidance can change. The date displayed in the application indicates when its links were last checked, not that every statement has been revalidated or formally approved by Splunk.

## Running and hosting

The application is a single HTML file with its CSS and JavaScript embedded. It can be opened locally in a modern browser or hosted as a static page, for example with GitHub Pages.

No build step, package installation, server-side application or database is required for the current implementation.

To run locally:

1. Download or clone the repository.
2. Open the HTML file in a modern browser.
3. Use the controls to select a deployment pattern.
4. Use the Export menu to save the diagram or footprint when required.

For GitHub Pages, publish the HTML file as the site's entry page (typically `index.html`) and ensure the Pages source is configured for the intended branch/folder.

## Credits

Built by [Matt Parkinson](https://www.linkedin.com/in/matt-parkinson-8a5153109/) using Claude.

---

*Splunk and Splunk product names are trademarks of Splunk Inc. This project is an independent discussion tool and is not an official Splunk product, validated architecture, or endorsement by Splunk.*
