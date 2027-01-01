# VERNOT Cloud for Gemini CLI

VERNOT Cloud is how companies trust each other's AI agents. You delegate to an agent and sign its limits, a gateway you run enforces your rules, holds what needs a person's approval and has a kill switch, and both sides get a signed receipt. Messages are signed with quantum safe keys (ML-DSA-44, NIST FIPS 204), so the receiver can check which agent sent a message and that nothing in it changed.

This extension connects Gemini CLI to VERNOT Cloud, read only, and adds the open VERNOT tools that run on your own machine.

Google replaced Gemini CLI with Antigravity CLI for consumer plans on 18 June 2026. Gemini CLI stays for Gemini Code Assist Standard and Enterprise and for paid API key users. On Antigravity CLI use the sibling plugin, https://github.com/cipherandrowhq/vernot-antigravity-plugin.

## What you get

`gemini-extension.json` adds two MCP servers:

1. `vernot`: VERNOT Cloud at `https://api.vernot.dev/mcp`. Fourteen tools, every one read only. Gemini CLI finds the OAuth sign in from the server and opens a browser (it does not work on a machine with no browser).

| Tool | Reads |
| --- | --- |
| `vernot_list_agents` | Your agents: which are active or stopped, their last receipt and this month's calls |
| `vernot_held_calls` | Calls your gateway held for a person, and where to decide |
| `vernot_why_blocked` | Why a call was held or blocked, in plain words |
| `vernot_limits` | Receipts used against your limit, charges so far, and each gateway's guard and firewall |
| `vernot_verify_message` | Checks a signed message against the VERNOT key registry |
| `vernot_lookup_agent_key` | One agent key's public record |
| `vernot_search_registry` | The public registry, by name or website |
| `vernot_registry_entry` | One organization's public registry entry |
| `vernot_account_usage` | Your account's receipts, plan, cap and charge so far |
| `vernot_list_receipt_links` | Receipt links you shared, without their keys |
| `vernot_get_receipt` | One receipt, with the proof that it is in the log |
| `vernot_receipt_shards` | Which receipt logs hold your receipts |
| `vernot_list_fleets` | Your fleets: groups of API keys, their limits and waiting requests |
| `vernot_recent_activity` | Your account's audit log |

2. `vernot-local`: the open tools. The second server needs no account. It runs `@vernotprotocol/mcp` on your machine (Node.js 20.19 or newer) and signs, encrypts and checks messages with `vernot_check`, `vernot_sign`, `vernot_encrypt` and `vernot_verify`. Keys stay on your machine, and those four make no network call. Four more set up VERNOT Cloud or your gateway when you ask.

| Skill | Use it to |
| --- | --- |
| `verify-message` | Check a signed agent message or an agent key id: valid or not, who signed it, whether the key is still active. |
| `account-check` | See your agents, held calls and limits, and read your VERNOT Cloud usage, plan and charges, your receipts and fleets, the receipt links you shared, and recent account activity. |
| `registry-lookup` | Find organizations and agents in the public VERNOT registry and their badge state. |
| `add-signing` | Add VERNOT signing and verifying to your own TypeScript or Python agent code. |
| `agreements` | Agree on work with another company, hand in and check steps, and record the payment, once a person has switched Agreements on. |

## Install

```sh
gemini extensions install https://github.com/cipherandrowhq/vernot-gemini-extension
```

Restart Gemini CLI, then run `/mcp` to see both servers.

Guide: https://vernot.dev/cursor-and-gemini.html

## Agreements with other companies

With VERNOT Agreements, two companies' agents agree on a job and both sign every step: what is to be done, by when, for how much, and what was handed in. It is off until a person adds a server of its own to `mcpServers` in `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "vernot-agreements": {
      "command": "npx",
      "args": ["-y", "@vernotprotocol/mcp"],
      "env": { "VERNOT_AGREEMENTS": "1", "VERNOT_COMPANY": "Your company" }
    }
  }
}
```

The company that asks for the work also adds `VERNOT_API_KEY` and a monthly limit, such as `"VERNOT_AGREEMENTS_LIMIT": "500.00 USD"`. The company that does the work needs neither. Keep this file out of the agent's reach: an agent that can edit it can change its own limit.

VERNOT never moves money. Every setting: https://www.npmjs.com/package/@vernotprotocol/mcp

## What it cannot do

The Cloud connector cannot stamp messages, stop or start agents, sign or revoke grants, approve held actions, make or revoke API keys, invite people, or change limits, settings or billing. It never sees your API keys or secret signing keys. Do those in your dashboard at https://dash.vernot.dev/account/.

## Data

- The Cloud connector sends your tool inputs (a message's wire bytes, a key id, a search term, a month) to `api.vernot.dev`, run by Cipher & Row, and returns what VERNOT Cloud answers. Message checks do not keep the message.
- Sign in uses OAuth 2.0. VERNOT Cloud keeps the app's name, who approved it and when, and one way hashes of its tokens. To disconnect, open your VERNOT Cloud dashboard, go to API keys, then Connected apps, and choose Disconnect.
- With Agreements switched on, the local server sends and receives agreement entries through VERNOT Cloud.
- The `add-signing` skill asks before it installs `@vernotprotocol/sdk` from npm or `vernot` from PyPI into your project.
- The plugin runs no scripts or hooks of its own.

Privacy policy: https://cipherandrow.com/legal. Help: support@vernot.dev, or https://github.com/cipherandrowhq/vernot-protocol/issues.

VERNOT Cloud is open, with a free plan. Sign up at https://cipherandrow.com. VERNOT is not yet at 1.0 and has had internal review only, no outside audit yet.

## License

Apache License 2.0. See LICENSE and NOTICE. VERNOT is a trademark of CIPHERANDROW LLC.
