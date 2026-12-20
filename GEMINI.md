# VERNOT

VERNOT signs messages between AI agents with quantum safe keys (ML-DSA-44, NIST FIPS 204), so the receiver can check which agent sent a message and that nothing in it changed.

Two MCP servers come with this extension:

- `vernot` is VERNOT Cloud (`https://api.vernot.dev/mcp`). Seven read only tools: `vernot_verify_message`, `vernot_lookup_agent_key`, `vernot_search_registry`, `vernot_registry_entry`, `vernot_account_usage`, `vernot_list_receipt_links`, `vernot_recent_activity`. It needs a VERNOT Cloud sign in (OAuth). It cannot stamp, change settings, or see API keys.
- `vernot-local` runs `@vernotprotocol/mcp` on this machine: `vernot_check`, `vernot_sign`, `vernot_encrypt`, `vernot_verify`. No account, no network calls, keys stay local.

Skills: `verify-message`, `account-check`, `registry-lookup`, `add-signing`. Use them when the user asks about a signed agent message, their VERNOT account, the VERNOT registry, or adding signing to code.

Never ask for or repeat a VERNOT API key or a secret signing key.
