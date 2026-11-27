# Gold AI Monitor — verified Railway recovery point

This file records the currently verified production recovery target. It is **not a source-code backup**.

## Production service
- Railway project: `d6becd8f-237c-47d4-882a-d887f6c6d32f`
- Production environment: `fd516d84-bca9-4198-a34d-938be6c5b6ec`
- Service: `gold-ai-monitor`
- Service ID: `6c305503-e429-44ba-abd4-31706c307df8`

## Last verified successful deployment
- Deployment ID: `a3c6b3e1-88cc-4984-85c4-03cb25eccf12`
- Snapshot ID: `8d4cc61b-040f-443e-ab6c-640f1685ec3e`
- Status: `SUCCESS`
- Created: `2026-11-27T21:35:28.247Z`
- Runtime image: `ghcr.io/railwayapp/function-bun:1.4.4`
- Railway reports this deployment as rollback-capable and redeploy-capable.

## Recovery
In Railway, open the `gold-ai-monitor` service in the production environment, open Deployments, locate deployment `a3c6b3e1-88cc-4984-85c4-03cb25eccf12`, and use Railway's rollback action if the current deployment fails.

Do not change the production source or redeploy from this repository. This repository currently does not contain the running application's complete source code. The source must be exported/recovered separately before this can be called a full GitHub code backup.

## Safety constraints
- PAPER / signal-only; no live trading.
- Do not modify the cTrader Bridge or Playbook as part of recovery.
- Never delete or replace the persistent `/data` volume.
- Never store API keys, Telegram tokens, or other secrets in this repository.
