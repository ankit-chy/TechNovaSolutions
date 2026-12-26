# TechNova Quote-to-Cash on Salesforce

A portfolio project that builds a Quote-to-Cash process on Salesforce for **TechNova Solutions**, a fictional software company that sells directly and through partners.

> **Status:** In progress. Items are ticked below as they are built.

## Business scenario

TechNova needs one system to:

- Manage partners and their program tiers
- Let partners register deals, and block duplicates
- Price quotes consistently and send extra discounts for approval
- Turn accepted quotes into orders and share them with an ERP system

## Process

Partner → Deal registration → Opportunity → Quote → Approval → Order → ERP and billing (simulated)

## Progress

- [x] Partner Program object
- [ ] Partner and deal registration
- [ ] Product catalog and pricing
- [ ] Quotes and discount approvals
- [ ] Orders and ERP integration
- [ ] Agentforce
- [ ] CI/CD with GitHub Actions

## Tech stack

- **In use:** Salesforce Developer Edition, Salesforce CLI, VS Code, Git
- **Planned:** Apex, Lightning Web Components, Flow, Agentforce, GitHub Actions

## Project structure

| Folder | Contents |
| --- | --- |
| `force-app` | Salesforce metadata: objects, fields and code |
| `config` | Salesforce project configuration |

## Deploy to your own org

You need the Salesforce CLI and a free Developer Edition org.

```bash
sf org login web --alias my-org
sf project deploy start --source-dir force-app --target-org my-org
```

## Note

TechNova Solutions is a fictional company. This project contains no real customer data.