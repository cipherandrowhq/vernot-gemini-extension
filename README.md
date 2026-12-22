# VERNOT Cloud for Gemini CLI

VERNOT Cloud signs and records messages between AI agents with quantum safe keys (ML-DSA-44, NIST FIPS 204), so the receiver can check which agent sent a message and that nothing in it changed. This extension connects Gemini CLI to VERNOT Cloud, read only, and adds the open VERNOT tools that run on your own machine.

Google replaced Gemini CLI with Antigravity CLI for consumer plans on 18 June 2026. Gemini CLI stays for Gemini Code Assist Standard and Enterprise and for paid API key users. On Antigravity CLI use the sibling plugin, `kit/vernot-antigravity-plugin`.

## What you get

`gemini-extension.json` adds two MCP servers:

1. `vernot`: VERNOT Cloud at `https://api.vernot.dev/mcp`. Seven tools, every one read only. Gemini CLI finds the OAuth sign in from the server and opens a browser (it does not work on a machine with no browser).

| Tool | Reads |
| --- | --- |
| `vernot_verify_message` | Checks a signed message against the VERNOT key registry |
| `vernot_lookup_agent_key` | One agent key's public record |
| `vernot_search_registry` | The public registry, by name or website |
| `vernot_registry_entry` | One organization's public registry entry |
| `vernot_account_usage` | Your account's receipts, plan, cap and charge so far |
| `vernot_list_receipt_links` | Receipt links you shared, without their keys |
| `vernot_recent_activity` | Your account's audit log |

2. `vernot-local`: the open tools. The second server needs no account. It runs `@vernotprotocol/mcp` on your machine (Node.js 20.19 or newer) with four tools, `vernot_check`, `vernot_sign`, `vernot_encrypt` and `vernot_verify`. Keys stay local and no tool makes a network call.

| Skill | Use it to |
| --- | --- |
| `verify-message` | Check a signed agent message or an agent key id: valid or not, who signed it, whether the key is still active. |
| `account-check` | Read your VERNOT Cloud usage, plan and charges, the receipt links you shared, and recent account activity. |
| `registry-lookup` | Find organizations and agents in the public VERNOT registry and their badge state. |
| `add-signing` | Add VERNOT signing and verifying to your own TypeScript or Python agent code. |

## Install

The manifest must sit at the root of a repository for the Gemini CLI gallery, so this folder is published as its own repository (proposed name `cipherandrowhq/vernot-gemini-extension`, topic `gemini-cli-extension`). From that repository:

```sh
gemini extensions install https://github.com/cipherandrowhq/vernot-gemini-extension
```

To try it before then, install from a local copy of this folder with `gemini extensions install <path>`. Restart Gemini CLI, then run `/mcp` to see both servers.

Guide: https://vernot.dev/cursor-and-gemini.html

## What it cannot do

The Cloud connector cannot stamp messages, make or revoke API keys, invite people, or change limits, settings or billing. It never sees your API keys or secret signing keys. Do those in your dashboard at https://dash.vernot.dev/account/.

## Data

- The Cloud connector sends your tool inputs (a message's wire bytes, a key id, a search term, a month) to `api.vernot.dev`, run by Cipher & Row, and returns what VERNOT Cloud answers. Message checks do not keep the message.
- Sign in uses OAuth 2.0. VERNOT Cloud keeps the app's name, who approved it and when, and one way hashes of its tokens. To disconnect, open your VERNOT Cloud dashboard, go to API keys, then Connected apps, and choose Disconnect.
- The `add-signing` skill asks before it installs `@vernotprotocol/sdk` from npm or `vernot` from PyPI into your project.
- The plugin runs no scripts or hooks of its own.

Privacy policy: https://cipherandrow.com/legal. Help: support@vernot.dev, or https://github.com/cipherandrowhq/vernot-protocol/issues.

VERNOT Cloud is open in early access, with a free plan. Sign up at https://cipherandrow.com. VERNOT is not yet at 1.0 and has had internal review only, no outside audit yet.

## License

Apache License 2.0. See LICENSE and NOTICE. VERNOT is a trademark of CIPHERANDROW LLC.
