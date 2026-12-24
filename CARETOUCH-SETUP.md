# CareTouch WhatsApp automation through Fabula

Prepared implementation; not deployed or activated.

This branch packages the tested customizations as a plain-text Git patch against upstream commit d5b642f01c03696e4fa9b886e89721cfa82b1ba5. The new fork is not yet writable by the connected GitHub integration; source is saved here through the owner's browser instead. The patch contains all application source, a database migration, tests and activation instructions.

Before a deployment build, apply it once from the repository root:

```sh
git apply --check caretouch-order-automation.patch
git apply caretouch-order-automation.patch
npm ci
npm run typecheck
npm test
npm run build
```

For repeatable clean deployments, set the hosting build command to `git apply caretouch-order-automation.patch && npm ci && npm run build`. This branch currently keeps upstream app code unchanged until that build step applies the patch.

After applying, read `docs/caretouch-orders.md` for the exact database, cron, Meta Coexistence, approved Utility template, API key and activation requirements. A separate Supabase project and Node.js host still need account setup. The CareTouch CRM version 151 is saved without deployment; its checkout opt-in draft is https://github.com/commercelabtn/carecomb-tunisia/pull/1.

No Lovable agent was invoked, no customer messages were sent and no live order, courier or stock data was changed.
