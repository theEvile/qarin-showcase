# Qarin — Egyptian Retail Price Intelligence

Qarin is an Egyptian online price-comparison platform. It helps shoppers search across supported online retailers, compare available offers, and open retailer listings.

**Live product:** https://qarin.me

## Product

Qarin combines a public web search interface with a Telegram experience. The web interface lets users search for products, select sources, review listings, and compare prices across stores.

Offeratak is a separate flash-deal experience within the wider product ecosystem.

## Screenshots

### Public homepage
<img width="1907" height="918" alt="Qarin public homepage" src="https://github.com/user-attachments/assets/7adfa420-911a-48c0-8edf-958f74d62bf4" />

### Product search and results
<img width="1906" height="920" alt="Qarin product search results" src="https://github.com/user-attachments/assets/48feb0c5-b7c7-4a2f-abb6-4888a817456a" />

### Product comparison
<img width="1916" height="920" alt="Qarin product comparison interface" src="https://github.com/user-attachments/assets/d0a49f39-ff6b-4167-b876-5812d7631852" />

## Engineering overview

- **Backend:** Python and FastAPI.
- **Interfaces:** public web frontend and Telegram integration.
- **Search:** source-based product retrieval, matching, filtering and comparison.
- **Infrastructure:** Caddy reverse proxy, Linux service management and VPS hosting.
- **Delivery:** GitHub Actions, pull-request checks and a separately authorized deployment workflow.

See:
- [Architecture](docs/architecture.md)
- [Search and filtering](docs/search-filtering.md)
- [CI/CD and release process](docs/ci-cd.md)

## My role

I lead the product direction and technical decisions for Qarin. My work covers product design, architecture, engineering review, quality verification and operational planning.

Implementation is AI-assisted, with human direction, review and verification of the resulting changes.

## Important note

Retailer prices, availability and listings can change. Qarin presents available results and directs users to retailer pages for purchasing.
