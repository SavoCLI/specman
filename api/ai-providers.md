# Configure Specman's AI providers (and don't hang the user)

Load when: AI buttons error, hang, or pick the wrong model; or you are
setting up `.specman/ai.json` for a human.

## Rule

Prefer the path that needs no key at all: the **OpenCode CLI provider**.
It reuses the user's own OpenCode sign-in (including a Go subscription),
auto-picks a working free model when none is configured, runs in a clean
temp directory, and times out at 90s. Credentials stay inside OpenCode.

## Providers

| `provider` in ai.json | Endpoint | Key from |
| --- | --- | --- |
| `opencode-cli` (default when `opencode` is on PATH) | local `opencode run` | existing OpenCode sign-in; free models need none |
| `opencode-go` | `https://opencode.ai/inference/go/openai/v1` | `OPENCODE_API_KEY` env, `apiKey` field, or `SPECMAN_AI_API_KEY` |
| `opencode-zen` | `https://opencode.ai/inference/openai/v1` | same |
| `openai` | `https://api.openai.com/v1` | `OPENAI_API_KEY` |
| `openai-compatible` | your `baseUrl` | per `apiKeyEnv`/`apiKey` |
| `ollama` | `http://localhost:11434` (native API) | none |

`ai.json` shape: `{ "enabled": true, "provider": "opencode-go", "model": "kimi-k3", "baseUrl": null, "apiKey": null, "apiKeyEnv": null }`.
Env overrides (win over file): `SPECMAN_AI_PROVIDER`, `SPECMAN_AI_MODEL`,
`SPECMAN_AI_BASE_URL`, `SPECMAN_AI_API_KEY` (highest-priority key source),
`SPECMAN_AI_ENABLED=false`. **Restart Specman after changing env vars** —
a long-running server never inherits another terminal's environment.

## Why this costs you (the hang, specifically)

A bare `opencode run` with no `--model` inherits the user's *default*
model. If that points at a local provider that isn't running (classic:
Ollama defined in their OpenCode config, server down), OpenCode retries
the dead endpoint for minutes. Specman therefore never relies on the
default: it auto-picks `opencode/big-pickle`, then free models, then other
`opencode/*` models. If a stored OpenCode API key "can't call models"
(403), free models stop working too — `opencode auth logout` restores
anonymous free access; an entitled Go/Zen key belongs in the direct-API
provider instead.

## Model catalogues are not interchangeable

- **OpenCode Go** = paid subset only (e.g. `kimi-k3`). Free Zen models
  (`muse-ember-1.1-free`, …) are *rejected* with "isn't included in OpenCode Go".
  Specman automatically retries those once against the Zen endpoint.
- **OpenCode Zen/Console** = free + paid models, same key works.
- Typing `opencode/<model>` (CLI form) into a direct-API field or dropping
  dots (`muse-ember-11-free`) used to fail; Specman normalizes both now.

## Boundaries

- Cloud providers receive spec context (titles, criteria, failure text).
  If the user wants everything local, steer them to `opencode-cli` free
  models or Ollama — and say so plainly.
- Never ask the user to paste a key into chat. The inline key form (shown
  where an AI button fails) or an env var is the channel.

## Check before merging

- `GET /api/v1/ai/status` (or the editor's AI error) shows reachable=true
  *before* you promise AI help will work.
- `.specman/ai.json` is gitignored if it contains `apiKey`.
