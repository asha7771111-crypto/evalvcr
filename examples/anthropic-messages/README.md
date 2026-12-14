# Anthropic Messages example

Record one Anthropic `POST /v1/messages` `tool_use` turn using `createVCRFetch`
(no `@anthropic-ai/sdk` runtime dependency), then replay it in CI with no
Anthropic API key, no network, and no running service.

From the repository root, after `pnpm install` and `pnpm build`:

```bash
node packages/core/dist/cli.js run examples/anthropic-messages --mode strict --cassette-dir examples/anthropic-messages/cassettes --no-persist
```

The checked-in cassette was generated using a synthetic Anthropic Messages
response, not a live account. Strict replay does not contact
`api.anthropic.com`.

The suite sets `scoreThreshold: 1`, so a missing or incorrect `get_weather`
`tool_use` block fails even when the security checks pass.

To record against your own Anthropic account, write the live recording to a
separate local directory:

```bash
ANTHROPIC_API_KEY=YOUR-KEY \
ANTHROPIC_MODEL=claude-sonnet-4-20250514 \
node packages/core/dist/cli.js run examples/anthropic-messages --mode record --cassette-dir .evalvcr/anthropic-messages
```

| Variable | Default | Notes |
| --- | --- | --- |
| `ANTHROPIC_BASE_URL` | `https://api.anthropic.com` | Base URL for the Messages API. A trailing `/` is ignored. |
| `ANTHROPIC_MODEL` | `claude-sonnet-4-20250514` | Sent in the request body. |
| `ANTHROPIC_VERSION` | `2023-06-01` | Sent as the `anthropic-version` header. |
| `ANTHROPIC_API_KEY` | empty | Sent as the `x-api-key` header. Only needed for `--mode record`. |
| `ANTHROPIC_TEMPERATURE` | `0` | Sent in the request body. |
| `ANTHROPIC_MAX_TOKENS` | `256` | Sent in the request body. |

To replay your own recording, use
`--mode strict --cassette-dir .evalvcr/anthropic-messages --no-persist` with the
same settings. Changing the base URL, model, prompt, `max_tokens`, or
temperature after recording makes strict replay fail, because the request
fingerprint includes the URL and body.

Anthropic authenticates with an `x-api-key` header. `evalvcr` scrubs `x-api-key`
to `[REDACTED:SECRET]` before writing the cassette and excludes headers from the
request fingerprint, so the key never lands in the file and rotated keys still
replay.
