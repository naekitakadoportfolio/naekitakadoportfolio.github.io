# Kaskade Intelligence Hub — discovery prototype

**Live demo:** https://naekitakadoportfolio.github.io/kaskade/

A frontend prototype of Kaskade's strategic merchant acquisition system: a Strategic CRM plus the new **Discovery Intelligence** research engine. Every merchant, person, signal, URL and figure is **fictional demonstration data**. No external service is connected and no email is ever sent.

## What's inside

| Path | Contents |
|---|---|
| `index.html` | The app: Strategic CRM (overview, accounts, profiles, pipeline, outreach approval) plus Discovery Intelligence (discovery, sources, website research, signals, AI research, qualification model, cost & usage) |
| `docs/PHASE1-AUDIT.md` | Repository audit, limitations, phase-by-phase plan with affected files |
| `db/001_discovery_intelligence.sql` | Postgres/Supabase migration for the 12 discovery tables, plus qualification models, views and RLS (not applied) |
| `docs/CONNECTORS.md` | Connector registry: cost, auth, rate limits, usage restrictions, env vars, cost controls |
| `src/connectors/adapter.ts` | TypeScript adapter contracts (interfaces only) |

## Run locally

Open `index.html` in a browser, or serve the folder:

```
npx serve kaskade
```

## Status

- Phase 1: repository audit and data architecture — done
- Phase 2: Discovery Intelligence UI with demonstration data — done
- Phases 3–7: connectors, website research, AI engine, CRM sync, testing and security — awaiting approval and Kaskade's inputs (see the Questions in the Reports view)

Demo interactions (stage changes, merges, promotions, notes, overrides) last only until the page is reloaded. Saved searches are kept in your browser.
