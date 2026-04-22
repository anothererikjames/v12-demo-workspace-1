# v12-demo-workspace-1

Postman v12 Native Git demo repo.

## Demo flow

1. In Postman → Workspaces → **+ Create workspace** → **Local repository folder**.
2. Point to this directory: `~/postman-demo-repos/v12-demo-workspace-1`.
3. Postman detects `.postman/config.json` and creates the workspace scoped to this repo.
4. Edit the spec at `postman/apis/demo-api/openapi.yaml` in Postman, add collections, etc.
5. Use the **Local / Cloud switcher** (top-right) to commit + push changes back to GitHub.

## Layout

- `.postman/config.json` — tells Postman how to interpret this repo.
- `postman/apis/demo-api/openapi.yaml` — starter OpenAPI spec.
- `postman/collections/` — collections go here.
- `postman/environments/` — environments go here.
