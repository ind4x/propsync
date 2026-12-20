# PropSync

Landing page and product portal for PropSync, a real estate CRM sold as a perpetual-license, self-hosted product instead of a monthly SaaS subscription. This repository contains only the showcase site, not the CRM itself. The site copy is in French; this README is in English.

## What the product promises

- On-premise or private cloud deployment (client VPS or bare metal) through Docker Compose recipes.
- Matching between client criteria, budgets, and active property mandates.
- One-click generation of lease agreements, sales mandates, and inspection records as PDFs.
- AI features with the client's own API keys (Gemini, Groq, OpenAI).
- Client data stays with the client, with no vendor lock-in.

The enterprise stack behind it is described on the page as Spring Boot 3 with PostgreSQL, an Angular 19 dashboard with Tailwind CSS, and Docker Compose.

## About this site

- `index.html` is a self-contained page: pricing tiers, lead modal, and a contact form that posts to FormSubmit (`formsubmit.co`).
- Vanilla JavaScript and CSS (variables, Flexbox, Grid). Fonts: Plus Jakarta Sans and JetBrains Mono.
- Logos are SVG files: `propsync-logo-dark.svg`, `propsync-logo-light.svg`, `propsync-mark.svg`.

## Preview locally

```bash
git clone git@github.com:ind4x/propsync.git
cd propsync
python3 -m http.server 8080
```

Open `http://localhost:8080`. Any static file server works. Note that the lead form submits to a live FormSubmit endpoint.

## Context

Built during an internship at Broker Immobilier.

## License

MIT. See [LICENSE](LICENSE).

## Author

Youssef Fellah (ind4x_) - https://github.com/ind4x

## Collaborators

This is a solo repository with no other collaborators. Issues and pull requests are welcome.
