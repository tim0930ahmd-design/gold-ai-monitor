# Gold AI Monitor — Recovery Record

> IMPORTANT: This is a recovery record, NOT a source-code backup. The full deployed `index.tsx` could not be exported from the Railway source API (it returned only 2 characters). Do not connect this repository to the production Railway service or deploy from it.

## Known-good production deployment at capture time
- Service: `gold-ai-monitor`
- Railway project: `d6becd8f-237c-47d4-882a-d887f6c6d32f`
- Production environment: `fd516d84-bca9-4198-a34d-938be6c5b6ec`
- Service ID: `6c305503-e429-44ba-abd4-31706c307df8`
- Deployment ID: `a3c6b3e1-88cc-4984-85c4-03cb25eccf12`
- Deployment status: `SUCCESS`
- Deployment timestamp: `2026-11-27T21:35:28.247Z`
- Railway snapshot ID: `8d4cc61b-040f-443e-ab6c-640f1685ec3e`
- Runtime image: `ghcr.io/railwayapp/function-bun:1.4.4`
- Start command: `bun run index.tsx`
- Runtime version from boot log: `2.6.0`
- Mode from boot log: `PAPER_ONLY`
- Persistent volume: `gold-ai-monitor-state`, mounted at `/data` (DO NOT DELETE)

## Railway rollback / redeploy reference
The latest known-good deployment above was reported by Railway as `canRollback: true` and `canRedeploy: true` at capture time. To restore that build, use Railway's redeploy action for service `6c305503-e429-44ba-abd4-31706c307df8` in environment `fd516d84-bca9-4198-a34d-938be6c5b6ec`, specifying deployment ID `a3c6b3e1-88cc-4984-85c4-03cb25eccf12`. This restores the existing Railway build; it does not restore source files to GitHub.

## Other deployment references
- Previous deployment: `7d1f1ab9-7f8c-4327-ac65-fc1ccc6f2d49` (REMOVED; reason deploy)
- Previous deployment: `4f14a1cb-f545-453a-beb5-392991837019` (REMOVED; reason redeploy)
- Failed deployment: `ff0581ee-6e83-4a0f-a750-8727389098f1` (FAILED; logs showed `Module not found "index.tsx"`)

## Safety constraints
- PAPER only; no live trading.
- Do not change the cTrader bridge or the separate Playbook service.
- Never delete or replace the `/data` volume.
- Do not deploy this repository to production: it currently contains no application source.
- Never store API keys, Telegram tokens, or other secrets in this repository.

## Remaining backup gap
A complete source export of the exact deployed `index.tsx` is still required. The Railway function-source retrieval returned a 2-character string for both current and deployed code, which is insufficient to reconstruct the application. Do not fabricate or substitute source based on logs.
