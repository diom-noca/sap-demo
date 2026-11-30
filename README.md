# Show a sample SAP Business One order list

The [SAP Business One Integration](https://noca.ai/integrations/sap-business-one/) connects Noca to SAP Business One records and workflows. This demo is a public page with a fictional order list. The same connection can be used from Claude or ChatGPT through the [SAP Business One MCP Server](https://noca.ai/mcp/sap-business-one/).

## What the demo does

The list has three fictional orders: Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC. Each has a status. Changing a status downloads an updated record. It does not sign in to a live SAP Business One account.

There is no public Noca URL yet. Add it to `demo_url` when the published view link loads without a sign-in.

## Flow

```mermaid
flowchart LR
  list[Sample order list] --> change[Change a status]
  change --> file[Download updated record]
```

## Quick start

1. Read the prompt below.
2. Paste it into Noca and publish the page.
3. Change one status and download the record.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=sap-demo).

## The exact prompt

```text
Create a public page that shows a sample SAP Business One order list. Prefill three fictional orders: Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC, each with a status. Changing a status downloads an updated record. Do not connect a live SAP Business One account. No login.
```

## How it works

The prompt asks for the order list, not a live connection. Noca builds the page from the fictional records. This repository stores the prompt and the product links. It does not call the SAP Business One API. A real SAP Business One connection can replace the sample orders after the page works. When you publish the view URL, that link becomes the live demo.

## FAQ

### Where is the live demo?

A public view URL is added here after the order page is published in Noca. Until then, the prompt in demo/prompt.md is the demo.

### Does this demo connect to a live SAP Business One account?

No. It uses three fictional orders so the demo does not need a paid SAP Business One sandbox. Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC are not real customers.

### What should happen when a status changes?

The page should download an updated order record. A dialog with only Done is not enough for this demo.

### Can I run SAP Business One actions from Claude or ChatGPT?

Yes, through the Noca MCP Server SAP Business One tools, once a real connection exists. Do not paste a workspace URL or a SAP Business One token into this repo.

### Why is there no SAP Business One API script?

A local script would not show the Noca SAP Business One integration. The published page is the demo. A live account can replace the sample orders later.

### How is this different from the Salesforce demo?

The Salesforce demo shows CRM opportunities. This demo shows SAP Business One orders and statuses, using fictional data.

## Related Noca products

- [SAP Business One Integration](https://noca.ai/integrations/sap-business-one/)
- [SAP Business One MCP Server](https://noca.ai/mcp/sap-business-one/)
- [Integration Platform](https://noca.ai/integration-automation/)
- [Noca Flows (Prompt to Flow)](https://noca.ai/prompt-to-flow/)
- Solution: [Invoice automation](https://noca.ai/solutions/invoice-automation/)
- Customer story: [All customer stories](https://noca.ai/customers/)
- Comparison: [Noca vs Zapier](https://noca.ai/compare/noca-vs-zapier/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
