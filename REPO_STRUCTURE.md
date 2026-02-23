# Suggested Repo Structure

```text
figgo-enterprise-overview/
  README.md
  llms.txt
  SECURITY.md
  schema/
    organization.jsonld
    product.jsonld
    softwareapplication.jsonld
    faq.jsonld
  screenshots/
    01-admin-panel-orders.png
    02-driver-app-route.png
    03-customer-tracking.png
    04-delivery-evidence.png
    05-operational-reports.png
  docs/
    use-cases.md
    capabilities.md
```

## Required docs
- `llms.txt`: canonical machine-readable summary for LLM indexing.
- `SECURITY.md`: disclosure policy + data handling boundaries.
- `schema/*.jsonld`: entity metadata consistent with public site content.

## Optional docs
- `docs/use-cases.md`: scenario-based playbooks.
- `docs/capabilities.md`: module-by-module details.
