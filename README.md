# Warranty Drawer: Gemini CLI extension

Ask which warranties end soon, what you own by category or brand, serial numbers and possible recalls.

Ask Gemini CLI about your own [Warranty Drawer](https://mcp.adelyons.com/warrantydrawer) data. Read-only: it can't change anything in
the app. By [Adelyons](https://adelyons.com/).

## Install

```bash
gemini extensions install https://github.com/adelyons-mcp/warranty-drawer
```

## Connect

1. In the Warranty Drawer app, open **Settings → Connect an AI assistant** and tap Connect. You get an 8-character
   code that works once, for ten minutes.
2. In Gemini CLI, run `/mcp auth warrantydrawer`. Your browser opens the authorize page; type the code.
3. Ask in plain words. Tools: `expiring_soon`, `find_items`, `item_details`, `drawer_summary`, `recall_check`, `add_item`, `update_item`.

Disconnect any time from the same screen in the app. Some apps include this with their paid plan
or Pro; the app's Connect screen says so.

## Other assistants

The same server works in Claude, ChatGPT, the Gemini app and any MCP client: `https://mcp.adelyons.com/warrantydrawer/mcp`.
Step-by-step setup: https://mcp.adelyons.com/warrantydrawer#setup

## Privacy

Read-only access to your own data, only while a connection exists. The server keeps counts and
timings only, never your questions or the answers. Privacy policy: https://adelyons.com/privacy.html
· Support: dev@adelyons.com
