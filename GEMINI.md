# VERNOT

VERNOT Cloud is how companies trust each other's AI agents. You delegate to an agent and sign its limits, a gateway you run enforces your rules, holds what needs a person's approval and has a kill switch, and both sides get a signed receipt. Messages are signed with quantum safe keys (ML-DSA-44, NIST FIPS 204), so the receiver can check which agent sent a message and that nothing in it changed.

Two MCP servers come with this extension:

- `vernot` is VERNOT Cloud (`https://api.vernot.dev/mcp`). Fourteen read only tools: `vernot_list_agents`, `vernot_held_calls`, `vernot_why_blocked`, `vernot_limits`, `vernot_verify_message`, `vernot_lookup_agent_key`, `vernot_search_registry`, `vernot_registry_entry`, `vernot_account_usage`, `vernot_list_receipt_links`, `vernot_get_receipt`, `vernot_receipt_shards`, `vernot_list_fleets`, `vernot_recent_activity`. It needs a VERNOT Cloud sign in (OAuth). It cannot stamp, change settings, or see API keys.
- `vernot-local` runs `@vernotprotocol/mcp` on this machine: `vernot_check`, `vernot_sign`, `vernot_encrypt`, `vernot_verify`. No account needed, those four make no network call, and keys stay local.

Skills: `verify-message`, `account-check`, `registry-lookup`, `add-signing`, `agreements`. Use them when the user asks about a signed agent message, their VERNOT account, the VERNOT registry, adding signing to code, or work agreed with another company.

Never ask for or repeat a VERNOT API key or a secret signing key.
