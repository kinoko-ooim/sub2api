# Sub2API Custom Changes

This file records local customizations applied for the private deployment.
Update this file every time a custom code change is made or deployed.

## Deployment

- Server: private deployment host
- Compose directory: private deployment compose directory
- Source directory: private deployment source directory
- Current custom image: `sub2api-custom:fast-priority-refresh-ui-20260528`
- Public admin URL: private deployment URL
- API base URL:
  - Cockpit custom provider can use the deployment base URL.
  - OpenAI-compatible SDKs usually use the deployment `/v1` base URL.

Before updating the running service, build the new Docker image first while the
current container keeps running. Then update `docker-compose.yml`, run
`docker compose up -d sub2api`, and verify container health. Back up
`docker-compose.yml` before every switch so rollback is immediate.

Rollback example:

```bash
cd <compose-directory>
cp docker-compose.yml.bak-YYYYMMDD-HHMMSS docker-compose.yml
docker compose up -d sub2api
docker compose ps sub2api
```

## 2026-05-28 Custom Fast Mode

### Account-level Fast switch

Added an OpenAI account-level Fast mode flag stored in account `extra`:

```json
{
  "openai_fast_mode": true
}
```

UI locations:

- Account list row: shows a `Fast` label and switch for OpenAI OAuth/API Key
  accounts.
- Create account modal.
- Edit account modal.
- Bulk edit account modal.

### Upstream request behavior

When the selected OpenAI account has Fast mode enabled, Sub2API injects:

```json
{
  "service_tier": "priority"
}
```

It intentionally avoids the legacy/invalid shape:

```json
{
  "service_tier": "fast",
  "model_speed": "fast"
}
```

Reason: upstream rejected the legacy `service_tier: "fast"` value with
`Unsupported service_tier: fast`. A direct test with the current
`service_tier: "priority"` value returned HTTP 200 and `status: completed`.

### Affected backend paths

- Native OpenAI `/responses` forwarding.
- Chat Completions to Responses conversion.
- Anthropic Messages compatibility path forwarding to OpenAI.
- Raw Chat Completions passthrough.
- Realtime/Responses WebSocket `response.create` frames.

### Usage logging

When account Fast mode is enabled, usage logging records Fast mode as
`service_tier = priority` for the request.

## 2026-05-28 Account Usage UI

Restored the OpenAI OAuth usage-window refresh control in the account list.
The button label is `主动查询` / `Active query`, and it calls the existing
account usage API with `source=active`.

This appears below the OpenAI OAuth 5h/7d usage bars in the `用量窗口` column.

## 2026-05-28 Docker Build Fix

Pinned `pnpm` in the Dockerfile to `10.10.0`.

Reason: building with the latest Corepack-selected `pnpm` caused Docker builds
to fail on the server due to newer ignored-builds behavior.

## Verification Commands

Local checks used for these changes:

```bash
cd frontend && pnpm run typecheck
cd backend && go test ./internal/service -run 'TestApplyOpenAIFastPolicyToBody_AccountFastModeInjectsFastFields|TestApplyOpenAIFastPolicyToBody_FilterRemovesField|TestApplyOpenAIFastPolicyToBody_PassNormalizesFastAlias'
```

Server health checks:

```bash
cd <compose-directory>
docker compose ps sub2api
docker inspect -f '{{.Config.Image}} {{.State.Health.Status}}' sub2api
docker compose logs --tail=80 sub2api
```

## Update Rule

For every future custom update:

1. Add a short dated section to this file.
2. Include the user-visible behavior change.
3. Include the backend/API behavior change if any.
4. Include the deployed Docker image tag.
5. Include verification or rollback notes when relevant.
