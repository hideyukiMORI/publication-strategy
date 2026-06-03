# Decision 0006: Hosted NeNe Family Trial via nenesuite.com

Date: 2026-06-03

## Status

Accepted (strategy — implementation in nene-suite / infra Issues later)

## Context

The maintainer plans to offer **free trials** of NeNe Family apps on a self-hosted server so operators can try the stack before cloning OSS repos. Domain choices affect messaging, ops cost, and confusion with framework vs product surfaces.

- **nene2.dev** is the NENE2 **framework** hub (landing, `/problems/*`, developer CTAs). Product trials must not dilute that audience.
- **NeNe Suite** is the multi-app installer and apex shell — trials that show Invoice + Clear + siblings together align with Suite, not with eight separate product brands.
- Products are **self-hosted OSS**; a maintainer-hosted demo must be labeled as demo/sandbox, not implied SaaS.

## Decision

1. **Primary trial / LP domain:** `nenesuite.com` (marketing + entry). Run sandbox workloads on **`demo.nenesuite.com`** (or equivalent subdomain) when separating LP from live demo.
2. **App routing:** reverse-proxy **subdomains** under the demo host (e.g. `invoice.demo.nenesuite.com`) or path prefixes — prefer subdomains for sibling HTTP/CORS parity with real installs.
3. **Do not** register per-product apex domains (e.g. `neneinvoice.com`) for the initial free-trial phase — cost, ops, and “official SaaS” confusion outweigh benefits.
4. **Keep nene2.dev** framework-only; link from profile/README to product repos and optional `nenesuite.com` trial, not the reverse.
5. **Per-product domains** may be reconsidered later for **single-product launch marketing**, not for the shared Suite sandbox.

## Alternatives Considered

| Alternative | Why not (for trial phase) |
| --- | --- |
| Eight product apex domains | High cost; fragments Suite story; looks like SaaS |
| Host trials on nene2.dev | Mixes developer framework hub with SMB product demo |
| Path-only on one host without Suite apex | Weaker match to Suite “login once, launch apps” UX |

## Consequences

- Publication and LP copy can say “Try on nenesuite.com” with disclaimer (demo, no data warranty, self-host for production).
- Infra Issues: TLS, tenant isolation, rate limits, Corpus/Concierge API cost caps.
- Product copy assets: [`nene-family-suite-copy.md`](../products/nene-family-suite-copy.md), [`.ja.md`](../products/nene-family-suite-copy.ja.md).

## References

- NeNe Suite scope: `nene-suite` repo `docs/explanation/product-vision.md`
- nene2.dev Phase 0: `docs/todo/current.md` in this repo
