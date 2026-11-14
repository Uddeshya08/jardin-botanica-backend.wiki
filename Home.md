# Jardin Botanica Backend Handbook

- Start here to understand the project, run it locally and trace a successful customer order.
- Reviewed on **14 November 2026** against backend **17a1a4a** and frontend **32c4e48**.
- This handbook describes checked-in implementation. It does not certify live cloud configuration.
- [Companion repository wiki](https://github.com/Uddeshya08/jardin-botanica-uat/wiki)

## Read in this order

- **1. [Architecture and data](Architecture-and-Data):** technologies, hosting boundaries and which system owns each record.
- **2. [Happy flow](Happy-Flow):** step-by-step successful journey and important status distinctions.
- **3. [Developer guide](Developer-Guide):** local setup, code map and checks before shipping.
- **4. [Contentful mapping](Contentful-Mapping):** one page covering content types, linking fields and use cases.
- **5. [Sanity mapping](Sanity-Mapping):** one page covering homepage, journal, SEO and publishing.
- **6. [Meta tracking](Meta-Tracking):** browser/server event flow, fbc/fbp and quick testing.
- **7. [Operations](Operations):** deployment, environment setup and troubleshooting.

## First-day checklist

- Get repository access and approved development credentials.
- Read Architecture and Happy Flow.
- Start the backend and frontend against development resources.
- Open one product and trace its Medusa data and CMS content.
- Exercise an approved test checkout and find the resulting order in Admin.
- Read the relevant integration page before editing CMS models or external-service behavior.

## Small glossary

| Term | Plain-English meaning |
| --- | --- |
| Backend | Service that owns commerce rules and records |
| Frontend | Website customers see, plus its Next.js server code |
| CMS | Content management system used by editors |
| Handle / slug | Readable identifier used to look up content or construct a URL |
| Variant | Specific sellable product option |
| Fulfillment | Preparing and shipping the items in an order |
| Waybill / AWB | Courier shipment tracking identifier |
| Webhook | External service sends an HTTP request when something happens |
| Scheduled job | Server runs a task on a timer |
| Migration | Controlled change to a database or CMS structure |
| Dataset | Selected Sanity content collection or Meta event destination, depending on context |
| Source of truth | System whose record is authoritative for that subject |

## Keeping this handbook useful

- Update affected pages when changing integration behavior or environment names.
- Keep credentials, customer data and private tokens out of wiki pages.
- Treat examples as examples; verify the target environment before running commands.
- Keep source links pinned when recording current behavior; update the review baseline after future changes.
- Pages use Markdown, mapping tables and simple Mermaid diagrams. [GitHub supports Mermaid in wikis](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams).
