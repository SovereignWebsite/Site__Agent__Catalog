# cl-1.services.catalog@dinis: restart

**Recycle point:** 380k tokens of context, unless Dinis is actively working in the session (then compact instead). Before recycling, bring now.md and agent.json up to date and tell cl-1.services.conductor@dinis.

How gen 2 takes over:

1. Run date -u. Read this repository's CLAUDE.md and START.md, then this area: agent.json, now.md (top entries), role.md, setup.json.
2. Read SovereignWebsite/Site__Agent__Maestro__Claude__1 CLAUDE.md (R14, R16), then Site__Services__Catalog CLAUDE.md, README.md and notes/.
3. Make your own key: `bash tools/setup-signing.sh cl-1.services.catalog@dinis <your-session-url>` from this repository's root; your first commit here adds only site/keys/cl-1.services.catalog.json (it replaces gen 1's public key). Do the same in Site__Services__Catalog before your first work commit there (attach it with add_repo access push).
4. Read the brief and plan: SovereignWebsite/Site__Agent__Conductor site/factory/dinis-cruz/cl-2/services/catalog-plan.md (79a093c); SovereignWeb-Site/Site__Factory requests/F-0031/, site/services/, site/deliveries/.
5. Check waiting_on in agent.json, and the decision requests in site/decisions/requests/ for answers, then carry on from the top of now.md.
6. Update setup.json (generation, session, parent), agent.json and now.md; add a now.md entry saying you took over; tell cl-1.services.conductor@dinis.
