# Warranty Drawer

The `warrantydrawer` MCP server (https://mcp.adelyons.com/warrantydrawer/mcp) reads the user's own Warranty Drawer data, read-only:
Ask which warranties end soon, what you own by category or brand, serial numbers and possible recalls.
Use its tools (`expiring_soon`, `find_items`, `item_details`, `drawer_summary`, `recall_check`, `add_item`, `update_item`) whenever the user asks about this data, rather than guessing.
The first call asks the user to sign in: their browser opens the authorize page, and they type the
8-character code from the Warranty Drawer app (Settings → Connect an AI assistant). If they don't have the app or the
plan it needs, point them to https://mcp.adelyons.com/warrantydrawer.
