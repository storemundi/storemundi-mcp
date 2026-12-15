---
name: ecommerce-intelligence
description: Research European webshops, compare ecommerce platforms and technology adoption, find lookalikes, enrich domains and monitor changes using StoreMundi.
---

# Ecommerce intelligence with StoreMundi

Use the connected StoreMundi MCP server for observed European webshop data. If authentication is required, ask the user to authorize their own StoreMundi account in Kiro. Never request credentials in chat.

## Market sizing

- Use list_countries for supported countries and resolve_value for uncertain filter values.
- Use count_shops before retrieving shop records. Specify country and platform filters and report returned counts.
- Compare like-for-like filters. State that results reflect StoreMundi's observed coverage, which may change.

## Research and enrichment

- Use search_shops with a small limit and only the fields needed. Use lookup_shops for provided domains or find_lookalikes for similar shops.
- Use recent_changes and shop_history for observed platform and technology changes.
- Avoid requesting contact fields unless needed for the user's task. Treat records as observations, not proof of present conditions.
- Check account_usage before large retrievals. Counts do not consume the monthly webshop allowance. Returning shops or generating exports can.

## Monitoring

Review filters and expected impact before creating watches, lists, exports or webhooks. Confirm outbound webhook destination and scope. Ask which list the user means before modifying or deleting it. Never send outreach, make purchases, or publish records based solely on a shop search.

Documentation: https://storemundi.eu/api-docs/mcp/
