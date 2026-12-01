# Laravel React Quote Builder

A full-stack quote and invoice builder for freelancers and small agencies. It is built with **Laravel 12**, **React** (via Inertia.js) and **TypeScript**.

> **Status:** Early development. Scope and roadmap are defined, and the app is being built in the open. See [ROADMAP.md](ROADMAP.md).

## What it does

- Create **clients** and reusable **line items / services**
- Build **quotes** with a live preview, discounts, tax and multiple currencies
- Send a quote link to the client, who can **accept or decline** it online
- Convert accepted quotes into **invoices** in one click
- Export branded **PDFs**
- Track status: draft → sent → accepted → invoiced → paid

## Tech stack

| Layer | Choice |
|---|---|
| Back end | Laravel 12, PHP 8.3 |
| Front end | React 19, TypeScript, Inertia.js |
| Styling | Tailwind CSS |
| Database | MySQL / SQLite (dev) |
| Auth | Laravel Breeze (Inertia React) |
| PDF | Browsershot or DomPDF (to be decided) |
| Testing | Pest (back end), Vitest + React Testing Library (front end) |
| CI | GitHub Actions |

## Architecture goals

- **Thin controllers**: business logic in action classes and services
- **Form Requests** for validation, **Policies** for authorisation
- **Money handled as integers** (minor units) to avoid floating-point errors
- **Reusable React components** with accessible forms and keyboard support
- **Test coverage** for quote calculations, status changes and permissions

## Getting started

Setup instructions will be added once the base app is scaffolded.

## Contributing

Feedback and issues are welcome.

## Licence

[MIT](LICENSE) © Mohammed Hussain Uzman Ali
