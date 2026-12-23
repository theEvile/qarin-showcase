# Qarin Architecture

Qarin uses a shared backend for its public web experience and Telegram integration.

## High-level request flow

```mermaid
flowchart TD
    WEB[Public Web Interface]
    TG[Telegram]
    EDGE[Caddy Reverse Proxy]
    API[FastAPI Application]
    SEARCH[Search Engine]
    SCRAPERS[Retailer Source Adapters]
    CACHE[Search Cache]
    VPS[Linux VPS]
    SERVICE[systemd Service Management]

    WEB --> EDGE
    TG --> EDGE
    EDGE --> API
    API --> SEARCH
    SEARCH <--> CACHE
    SEARCH <--> SCRAPERS
    SEARCH --> API
    API --> WEB
    API --> TG

    SERVICE --> API
    VPS --> EDGE
    VPS --> SERVICE
```

## Main components

### Interfaces
The public website provides product search and price-comparison views. Telegram provides a separate interface to the platform.

### Application layer
FastAPI handles incoming web requests and the application's HTTP integration points.

### Search layer
The search engine coordinates source selection, retrieval, matching, filtering and comparison.

### Retailer integration
Source adapters retrieve product listings from supported retailers. The search engine processes returned results before presenting them.

### Cache
The search layer uses a source-aware cache to reduce unnecessary repeated retrieval.

### Hosting and traffic
Caddy sits in front of the application as a reverse proxy. The application runs as a managed Linux service on VPS infrastructure.

This diagram is a conceptual overview, not a deployment specification. It intentionally excludes internal paths, host configuration, network details and retailer-specific implementation.
