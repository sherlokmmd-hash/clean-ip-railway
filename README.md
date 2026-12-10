# Clean-IP Panel — Railway copy

A fresh, Railway-ready copy of the panel. The repository root contains `railway.json` and `Dockerfile`; the application source is kept in this folder:

`7 color themes, Top-50 clean-IP preset, bulk IP quick actions, PasarGuard channel rewrite`

External channel promotions and links were removed. Internal HTML element IDs required by the interface remain unchanged. The unrelated Blitz Cloud workflow, promotional README, and bundled ZIP were not copied.

## Railway deployment

1. Create a Railway project and deploy this GitHub repository from its root.
2. Railway will use `railway.json` and the root `Dockerfile`.
3. Review service logs and the `/healthz` health check after deployment.
4. Set or rotate the panel owner password through the panel's supported setup flow. Never commit passwords, tokens, or personal identifiers to Git.

No personal chat identifiers or sample server IDs are included in this copy.
