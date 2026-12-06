# DELFINO NEAPOLITANO — Control Center Prototype

Static browser prototype for Phase 1 discovery and workflow testing.

## Run locally
Open `index.html` in a modern browser. No build step or external dependency is required.

## Deploy preview
The repository root contains `index.html`, so it can be imported into a static hosting project such as Vercel or GitHub Pages.

## Scope
- Responsive Control Center navigation
- Synthetic legal entities, counterparties, invoices, payments and approvals
- Entity filter and register search
- Local demo record creation
- Local-only approval review interaction
- Treasury, ledger and operations sample views

## Important limitations
This is a static frontend prototype. It has no backend, database, authentication, persistent storage, real provider adapter, accounting engine or live bank connectivity. Browser-created records exist only in the current page session and are lost on reload. All financial figures and entities are fictional. No real payments can be initiated or approved.

Next engineering step: implement a server-side CORE API, PostgreSQL schema, authentication/authorization, audit events, transactional outbox and tested domain services before treating any workflow as operational.
