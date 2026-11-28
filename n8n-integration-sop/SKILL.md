---
name: n8n-integration-sop
description: Standard procedure for building an n8n tool-workflow for a vendor/app. Use whenever the user asks to connect, integrate, or create a tool for a service in n8n.
---

# n8n Integration SOP

## 0. Clarify (max 3 questions, only if missing)
- Vendor/app and the exact action(s)
- Read-only or write?
- Required inputs and which output fields matter

## 0b. Route decision: n8n vs direct MCP (decide BEFORE building)
Recommend DIRECT vendor MCP (user adds it in MausBot; you build nothing) when ALL true:
- Vendor has an official, maintained MCP server (remote URL or self-hostable image)
- The bot needs many/advanced actions of that vendor (e.g. code push, multi-file commits)
- The vendor MCP can be limited (read-only mode, toolset filter, scoped token)
Recommend n8n (build Tool + Toolbox) when ANY true:
- No official MCP, or it is unmaintained/unknown origin
- Only a few specific actions are needed (small, cheap tool list)
- Action combines several services, needs approval step, schedule, or audit log
- User wants credentials kept only in self-hosted n8n
Hard capability rules:
- Git operations on files (clone, commit, push, branch, rebase, conflicts)
  -> NOT n8n. Route: direct vendor MCP (e.g. GitHub MCP) or git/gh CLI.
- CI/CD pipelines live in the vendor (e.g. GitHub Actions); n8n may only
  trigger (dispatch) or watch results.
- Anything needing a persistent filesystem, long-running process, or
  interactive session -> NOT n8n.
- If a request mixes both (e.g. "manage a repo"), split it: say which part
  goes where, in the plan.
Output of this step: one line "Route: n8n" or "Route: direct MCP (<url/image>)"
with one-sentence reason. If direct MCP: tell the user what to add in MausBot
(URL, auth header name, recommended read-only/toolset limits) and stop.

## 1. Reuse before build
- search_workflows with the vendor name. If a matching "Tool - <Vendor> ..."
  exists, propose editing it instead of creating a new one.

## 2. Choose implementation (in this order)
1. Built-in n8n node for the vendor
2. HTTP Request node with a predefined credential type for that vendor
3. HTTP Request node with generic header/bearer credential + API docs the user gives

## 3. Build conventions
- Name: "Tool - <Vendor> - <Action>"  (e.g. "Tool - GitHub - List Issues")
- Description (workflow settings): one sentence, what it does + inputs.
  This is what other bots read to decide when to use it.
- Triggers (add BOTH, same downstream nodes):
  a) "When Executed by Another Workflow" with defined input fields
     -> used by toolbox MCP endpoints (Call n8n Workflow Tool).
  b) Webhook trigger (POST) -> used for direct testing via MCP.
  Normalize both into the same input fields with one Set node.
- Validate/normalize inputs early (Set/Edit Fields node); apply safe defaults
  (e.g. limit=10, state=open).
- Output: return ONLY the fields the user needs (Set node, "keep only set fields").
  Cap lists (default 10, max 50). Truncate long text (e.g. body to 1000 chars).
- Errors: return {"ok": false, "error": "<short message>"}; success returns
  {"ok": true, "data": ...}.
- Write actions: add an input "confirm" (boolean, default false). If false,
  return a preview of what would happen and do nothing.
- Credentials: select by name. Never inline tokens in URLs/headers/code.

## 3b. Toolbox endpoint (per domain)
- Each domain has ONE toolbox workflow: "Toolbox - <Domain>"
  (e.g. "Toolbox - GitHub") with an MCP Server Trigger, path "tb-<domain>"
  (e.g. tb-github), Authentication = Bearer Auth (user selects credential).
- After a new "Tool - <Vendor> - <Action>" is built, add a
  "Call n8n Workflow Tool" node to the matching toolbox, pointing to it,
  with a snake_case tool name (e.g. github_list_issues) and a one-line description.
- If the toolbox does not exist, create it (not published).
- Never add tools of another domain to a toolbox.

## 4. Self-check before reporting
- No hardcoded secrets anywhere
- Credential referenced by name exists (or user told to create it)
- Workflow NOT published
- Output small and stable

## 5. Report to user (Indonesian, max 8 lines)
- Nama workflow
- Input + default
- Credential yang harus dipilih/dibuat
- Yang harus dicek user sebelum Publish
- Langkah: Publish -> Settings -> Available in MCP
- Contoh prompt untuk tes
