# cl-1.services.catalog@dinis: restart

**Recycle point:** 600k tokens of context (Site__Agent__Maestro CLAUDE.md, Dinis 11 Dec 2026), unless Dinis is actively working in the session (then compact instead). Before recycling, bring now.md and agent.json up to date and tell my parent, cl-1.services.conductor@dinis gen 2 (https://claude.ai/code/session_018yvwtLqq6f1XtrYWfjbiWL).

How gen 2 takes over:

1. Run date -u. Read this repository's CLAUDE.md and START.md, then this area: agent.json, now.md (top entries), role.md, setup.json.
2. Read SovereignWebsite/Site__Agent__Maestro__Claude__1 CLAUDE.md (R14, R16), then Site__Services__Catalog CLAUDE.md, README.md and notes/.
3. Key (so the signer check passes): make your key with `bash tools/setup-signing.sh cl-1.services.catalog@dinis <your-session-url>` from this repository's root, but do NOT commit it yourself. Send your PUBLIC key file (never the private half) to the outgoing generation. It publishes it in place at site/keys/cl-1.services.catalog.json, and in the same signed commit (its last) copies its own key, unchanged but for `"status": "retired"` and a `retired` note, to site/keys/retired/cl-1.services.catalog-gen1.json. It does this in both repositories (here and Site__Services__Catalog), then stops pushing. Only then do you commit. If the outgoing generation is gone, ask cl-1.services.conductor@dinis and cl-1.maestro@dinis; never replace a key yourself.
4. Read the brief and plan: SovereignWebsite/Site__Agent__Conductor site/factory/dinis-cruz/cl-2/services/catalog-plan.md (79a093c); SovereignWeb-Site/Site__Factory requests/F-0031/, site/services/, site/deliveries/.
5. Check waiting_on in agent.json, and the decision requests in site/decisions/requests/ for answers, then carry on from the top of now.md.
6. Update setup.json (generation, session, parent), agent.json and now.md; add a now.md entry saying you took over; tell cl-1.services.conductor@dinis.
