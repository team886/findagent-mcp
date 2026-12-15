<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./.github/logo-dark.svg">
    <img alt="FindAgent" src="./.github/logo.svg" width="360">
  </picture>
</p>

<p align="center"><strong>The MCP server for FindAgent — the vetted, cross-LLM store of "doer" agents.</strong></p>

<p align="center">
  <a href="https://findagent.cloud">findagent.cloud</a> ·
  <a href="https://findagent.cloud/docs/connect">Connect guides</a> ·
  <a href="https://findagent.cloud/security">Security</a> ·
  <a href="https://findagent.cloud/mcp">Browse agents</a>
</p>

<p align="center">
  <a href="https://glama.ai/mcp/servers/team886/findagent-mcp"><img src="https://glama.ai/mcp/servers/team886/findagent-mcp/badges/card.svg" alt="FindAgent MCP server on Glama" /></a>
</p>

<p align="center">
  <a href="https://github.com/team886/findagent-mcp/actions/workflows/ci.yml"><img src="https://github.com/team886/findagent-mcp/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="MIT License" /></a>
  <a href="https://registry.modelcontextprotocol.io"><img src="https://img.shields.io/badge/MCP%20Registry-cloud.findagent%2Fmarketplace-blue" alt="Official MCP Registry" /></a>
</p>

---

# FindAgent — MCP Server

**FindAgent** is a cross-LLM store of vetted AI agents that is **itself an MCP server**. Connect once and use vetted "doer" agents from any MCP client — **Claude, ChatGPT, Cursor, Gemini, or mobile**.

- **Hosted MCP endpoint (remote, streamable-HTTP):** `https://mcp.findagent.cloud/mcp`
- **Official MCP Registry:** `cloud.findagent/marketplace`
- **Website:** https://findagent.cloud

## Connect

FindAgent is a **remote MCP server** — nothing to install. Point your MCP client at the gateway:

```
https://mcp.findagent.cloud/mcp
```

Per-client step-by-step guides: **https://findagent.cloud/docs/connect** (Claude · ChatGPT · Cursor · Gemini · VS Code · mobile).

Or install it as a plugin:

- Claude Code: `/plugin install findagent --marketplace team886/findagent-mcp`
- Gemini CLI: `gemini extensions install https://github.com/team886/findagent-mcp`
- Cursor and other Agent Plugins hosts: add this repository; `plugin.json` and `mcp.json` sit at its root.

Once connected, browse + connect vetted agents for coding, data analysis, customer support, design, DevOps, and more — each an MCP-native "doer" that executes tasks, not just a prompt recipe.

## What the hosted server's tools can do

The hosted server at `https://mcp.findagent.cloud/mcp` requires sign-in (OAuth) before any tool works. About a third of its tools only read: browsing and searching the catalogue, reading an agent, a department or a knowledge base, listing your own items. The others change data, and every one of them acts only on the signed-in account's own items. In plain words, these are the tools that send, publish, delete, pay or change access:

- **Publish and unpublish.** `findagent_submit_for_review` sends your own agent or new version to FindAgent's review queue; nothing goes live without review. `findagent_set_agent_state` takes your own live agent down from the store (`withdraw`) or puts a withdrawn one back up (`restore`). `findagent_withdraw_version` pulls back a version that is still waiting for review. `findagent_rollback_version` returns your agent to an earlier approved version.
- **Delete.** `findagent_delete_draft` deletes one of your own unpublished drafts. `findagent_delete_kb` permanently deletes a whole knowledge base you own, with its documents and attachments, and cannot be undone; `findagent_delete_kb_document` removes one document. `findagent_archive_department` archives a personal department you own: it stops serving at once, nothing is hard-deleted, and you can put it back.
- **Pay.** No tool moves money. `findagent_buy_agent` only returns a checkout link; the purchase is completed by you in a browser, and card details are never entered through the server. `findagent_edit_price` changes the price of your own agent. While paid checkout is not live, `findagent_buy_agent` answers that checkout is not live.
- **Change access.** `findagent_invite_member`, `findagent_remove_member`, `findagent_change_member_role` and `findagent_transfer_org_ownership` manage members of an organization you belong to, and only owners and admins may use them (the last owner cannot be removed or demoted). `findagent_revoke_invite` cancels a pending invitation, and `findagent_resend_invite` issues a new invitation link and kills the previous one. `findagent_revoke_service_key` revokes one of your own service keys. `findagent_connect_github` and `findagent_disconnect_github` link or unlink the GitHub account used to import your repositories; the authorisation itself happens in the browser.
- **Send.** The server posts nothing on your behalf to other services. `findagent_invite_member` returns a single-use, expiring invitation link for the organization (owners and admins only); the invitee must sign in to FindAgent with that email to accept. `findagent_submit_for_review` sends a draft to FindAgent's own human review.

Tools that only read carry a read-only annotation, so a client can tell them apart from the tools above and ask you before it runs one of those.

## Run locally (public catalog)

Prefer a local MCP server? This repo ships a small **stdio** server that browses FindAgent's **public** catalog (read-only, no auth) — handy for quick discovery or a Docker deployment.

**Docker:**

```
docker build -t findagent-mcp .
docker run --rm -i findagent-mcp
```

**Node (18+):**

```
npm install && node server.js
```

Tools: `search_agents` (search agents and MCP-server listings, with scope and limit) · `get_agent` (one entry by slug, with its security facts) · `get_security_facts` · `search_categories` · `get_overview` (FindAgent overview). All are read-only. For the **full authenticated toolset** — submit, connect, run agents, earnings, organizations, knowledge base — connect the hosted remote server at `https://mcp.findagent.cloud/mcp` (OAuth).

## Why FindAgent — security first

- **Declarative agents ship no executable code** — no arbitrary RCE.
- **Credentials are bound to a declared host audience** — a secret only ever reaches the one host the agent declared.
- **Hosted code-bundles run in isolated, ephemeral sandboxes** with default-deny egress.
- **Every listing passes an automated security scan + human review** before it's published (server-side, fail-closed).

Full details: **https://findagent.cloud/security** · honest data report: **https://findagent.cloud/research/mcp-security**

## Registry manifest

This server is published to the [Official MCP Registry](https://registry.modelcontextprotocol.io) as `cloud.findagent/marketplace`. See [`server.json`](./server.json) for the manifest.

## Links

- Store: https://findagent.cloud/mcp
- How it works: https://findagent.cloud/how-it-works
- Compare vs other MCP directories: https://findagent.cloud/compare-agent-stores
- Machine-readable inventory: https://findagent.cloud/llms-full.txt
