# AutoAgency (AutoAgencia) connector

This extension connects to the AutoAgency MCP server. The owner signs in with their AutoAgency account and chooses the permissions.

- Each tool is marked read-only, write, or "only with the owner's yes".
- Anything that spends money, changes live ads, messages a customer or publishes needs the owner's explicit yes first.
- Budget, schedule and cities of ads are the owner's decisions.
- Start with `get_capabilities` to see what works in the workspace.
