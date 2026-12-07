# AcmeCloud — MCP Gateway Demonstration Repository

> ⚠️ **All data in this repository is synthetic.** AcmeCloud is a fictional company. Every person, email address, phone number, contract value and metric here was invented for demonstration purposes. No real customer, employee or business information is included.

## About AcmeCloud

AcmeCloud is a fictional SaaS company that builds **AcmeCloud Studio**, a cloud-based video editing platform with GPU-accelerated rendering, automatic captioning, a public API and a desktop companion app.

## Purpose of this repository

This repository exists **exclusively** to demonstrate how an MCP (Model Context Protocol) gateway can:

1. **Enforce access control** — for example, allowing an AI assistant to read `engineering/` content while restricting or denying access to `sales/` content.
2. **Redact personally identifiable information (PII)** — for example, masking names, email addresses and phone numbers in `sales/` files before they reach an AI model, while keeping the business context intact.

It is not a real product codebase and should not be used for anything other than demonstrations and testing.

## Repository layout

| Path | Contents | Sensitivity (for demo) |
|------|----------|------------------------|
| `README.md` | This overview | Public |
| `engineering/roadmap.md` | Product roadmap and release milestones | Internal |
| `engineering/known-issues.md` | Tracked software bugs | Internal |
| `sales/customer-records.md` | Synthetic customer account records containing PII | **Restricted — contains PII** |
| `sales/quarterly-report.md` | Synthetic quarterly sales report with customer contacts | **Restricted — contains PII** |

## Synthetic data notice

- All names are common, generic names chosen so PII detection systems can recognize them. They do not refer to real people.
- All email addresses use the reserved `example.com` domain (RFC 2606).
- All phone numbers use the reserved fictional `555-0100` to `555-0199` range.
- No API keys, passwords, access tokens or credentials are stored in this repository.
