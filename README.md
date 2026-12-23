<p align="center"><img src="logo-512.png" width="72" height="72" alt="Humanless"></p>

# Humanless MCP server

Give an agent an identity for accounts you authorize. Humanless supports email, inbound SMS, TOTP authenticators and passkeys. You can require owner approval before releasing incoming codes or sign-in links.

**Example:** An agent downloads invoices from a supplier portal each morning. If the portal asks for a fresh email code, the owner can review the request before the job continues. A denied or expired request stops the job.

[Connect your MCP client](https://usehumanless.com/docs/mcp?utm_source=github-mcp&utm_medium=readme) · [Set up owner approval](https://usehumanless.com/docs/approvals) · [Check passkey support](https://usehumanless.com/docs/passkeys)

This repository holds the connection details for the hosted, remote MCP server. There is nothing to install.

- **MCP endpoint:** `https://api.usehumanless.com/mcp`
- **Transport:** Streamable HTTP, stateless (POST only; GET and DELETE return 405)
- **Auth:** `Authorization: Bearer hl_live_...` (the same API key as the REST API)
- **Get a key:** https://app.usehumanless.com/?utm_source=gh-mcp&utm_medium=readme
- **Website:** https://usehumanless.com/?utm_source=gh-mcp&utm_medium=readme
- **Registry name:** `com.usehumanless/humanless`

> **Use policy.** Use Humanless only with accounts you own or are authorized to use: logins you (or your organization or client) hold, and test accounts on apps you build. Do not use it to create accounts in bulk, to sign in to accounts that aren't yours, or to get around a site's verification or fraud controls. See the [Terms](https://usehumanless.com/terms).

## Tools

| Tool | What it does | Arguments | Annotations |
| --- | --- | --- | --- |
| `create_verification_identity` | Creates a disposable or persistent identity: an email address (`email`), a TOTP secret to enroll as an authenticator app (`totp`), and/or a dedicated receive-only US SMS number (`sms`). | `channels` (array of `email`/`sms`/`totp`, 1 to 3 items, default `["email"]`), `ttl_seconds?`, `domain?` | not read-only, not destructive |
| `wait_for_verification_code` | Blocks until the next message for the identity arrives, then returns the extracted OTP and/or magic link. A timeout is not an error: call it again. Each message is returned once. | `identity_id`, `channel?` (`any`/`email`/`sms`, default `any`), `timeout_seconds?` (default 30, max 60), `since_unix_ms?` | not read-only, not destructive |
| `get_totp_code` | Returns the current 6-digit TOTP code and how many seconds it stays valid. | `identity_id` | read-only |
| `delete_verification_identity` | Deletes the identity. The address stops receiving mail and the identity no longer counts toward the plan's active-identity limit. Safe to call more than once. | `identity_id` | destructive, idempotent |
| `list_identities` | Lists the identities this key can use (scoped agent keys: only theirs). | `include_ended?`, `limit?`, `cursor?` | read-only |
| `enroll_authenticator` | Imports a site's existing TOTP authenticator (its 2FA QR code or setup key) onto an identity and returns the current code. | `identity_id`, one of `otpauth_uri` / `secret` / `qr_image` | not read-only |
| `get_authenticator_code` | Current code of an imported authenticator. | `identity_id`, `authenticator_id` or `issuer` | read-only |
| `list_authenticators` | The identity's authenticators (never secrets). | `identity_id` | read-only |
| `store_backup_codes` / `use_backup_code` | Store a site's recovery codes; hand out one unused code. | `identity_id`, `authenticator_id`, `codes` | not read-only |
| `revoke_authenticator` | Revokes an imported authenticator. | `identity_id`, `authenticator_id` | destructive |

For approved browser workflows, the [passkey tools](https://usehumanless.com/docs/passkeys) include `list_passkeys`, `register_passkey`, `use_passkey` and `delete_passkey`. A browser integration must handle the site's WebAuthn ceremony. The private key stays with Humanless.

Typical flow: `create_verification_identity`, then fill in and submit your app's form, then `wait_for_verification_code`, then enter the code or open the link. Call `get_totp_code` if the flow enrolls 2FA, and `delete_verification_identity` when you are done.

Errors come back as tool results with `isError: true`. The text gives the status, the error code and what to do next. `structuredContent.error` holds `{ status, code, message, retry_after_seconds, details? }`. For example, `credits_exhausted` means the account has no credits left: top up at the URL in `details.billing_url`.

## Setup

Replace `hl_live_YOUR_KEY` with your API key. Do not commit keys to shared config. Use your client's secret or input mechanism where it has one.

### Claude Code

```bash
claude mcp add --transport http humanless https://api.usehumanless.com/mcp \
  --header "Authorization: Bearer hl_live_YOUR_KEY"
```

Add `--scope user` to make it available in all projects.

### Claude Desktop

Claude Desktop's config file starts local (stdio) servers, so bridge to the remote server with `mcp-remote`:

```json
{
  "mcpServers": {
    "humanless": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote", "https://api.usehumanless.com/mcp",
        "--header", "Authorization:${HUMANLESS_AUTH}"
      ],
      "env": { "HUMANLESS_AUTH": "Bearer hl_live_YOUR_KEY" }
    }
  }
}
```

The header value goes through an environment variable because some platforms mangle spaces inside `args`.

### Cursor

`~/.cursor/mcp.json`, or `.cursor/mcp.json` in a project:

```json
{
  "mcpServers": {
    "humanless": {
      "url": "https://api.usehumanless.com/mcp",
      "headers": { "Authorization": "Bearer hl_live_YOUR_KEY" }
    }
  }
}
```

### VS Code (GitHub Copilot agent mode)

`.vscode/mcp.json`. VS Code prompts for the key once and stores it securely:

```json
{
  "servers": {
    "humanless": {
      "type": "http",
      "url": "https://api.usehumanless.com/mcp",
      "headers": { "Authorization": "Bearer ${input:humanless-api-key}" }
    }
  },
  "inputs": [
    {
      "type": "promptString",
      "id": "humanless-api-key",
      "description": "Humanless API key (hl_live_...)",
      "password": true
    }
  ]
}
```

### Any other MCP client

Any client that supports Streamable HTTP with custom headers will work:

```json
{
  "type": "http",
  "url": "https://api.usehumanless.com/mcp",
  "headers": { "Authorization": "Bearer hl_live_YOUR_KEY" }
}
```

### TypeScript (MCP SDK)

```ts
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js";

const client = new Client({ name: "my-e2e-suite", version: "1.0.0" });
await client.connect(
  new StreamableHTTPClientTransport(new URL("https://api.usehumanless.com/mcp"), {
    requestInit: { headers: { Authorization: `Bearer ${process.env.HUMANLESS_API_KEY}` } },
  }),
);
const { structuredContent: identity } = await client.callTool({
  name: "create_verification_identity",
  arguments: { channels: ["email"] },
});
```

### Smoke test with curl

```bash
curl -s https://api.usehumanless.com/mcp \
  -H "Authorization: Bearer $HUMANLESS_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Notes

- `wait_for_verification_code` holds the request open for up to `timeout_seconds`, which is 60 at most. Any proxy between your agent and Humanless needs an idle timeout above 60 seconds.
- Pass `since_unix_ms`, set to a time just before you submitted the form, to catch a message that arrived before the wait started.
- Each MCP request counts toward the same per-key rate limit as the REST API. Over the limit, you get HTTP 429 with `Retry-After`.
- Prefer REST? The same features are available at `https://api.usehumanless.com/v1` (`POST /v1/identities`, `GET /v1/identities/:id/wait`, `GET /v1/identities/:id/totp`, `DELETE /v1/identities/:id`).

## Plans

- **Free tier:** 25 email or TOTP identities/month, 2 active at once (verified email, no card)
- **Pay as you go:** $0.06 per identity and $0.75 per 1,000 emails received, from prepaid credits (top-ups from $10, no subscription)
- **Starter** $17/month ($14 billed annually): 10 identities active at once, 10,000 emails/month
- **Team** $59/month ($49 billed annually): 50 active, 50,000 emails/month, per-agent scoped keys, audit log, own email domain (set up with us)
- **Scale** $169/month ($139 billed annually): 250 active, 250,000 emails/month, priority support
- **Enterprise** from $5,000/year: hello@usehumanless.com
- **SMS numbers (live):** dedicated receive-only US numbers at $5 per number per 30 days + $0.10 per received SMS from credits, or SMS Builder $49/month (1 number + 500 SMS) / Pro $199/month (5 numbers + 2,500 SMS), or forward SMS from a number you own.

Try it free with a demo sandbox key: `POST https://api.usehumanless.com/v1/sandbox/keys` (no account).

The current prices are at https://usehumanless.com/pricing.md.

## Related repositories

- [usehumanless/humanless-js](https://github.com/usehumanless/humanless-js): TypeScript SDK and CLI (`npm i humanless`) and Playwright fixture (`npm i -D @usehumanless/playwright`)
- [usehumanless/humanless-python](https://github.com/usehumanless/humanless-python): Python SDK (`pip install humanless`)
- [usehumanless/skills](https://github.com/usehumanless/skills): Agent Skill and Claude Code plugin

## Privacy and support

- Privacy policy: https://usehumanless.com/privacy
- Terms: https://usehumanless.com/terms
- Support: hello@usehumanless.com

Humanless is built by Ninety Nine Oranges.
