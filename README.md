<p align="center"><img src="twinethos-shield.png" alt="TwinEthos" width="96"></p>

# TwinEthos

For chat and building: ask which AI laws apply, review your app, guards to add.

[![TwinEthos MCP connector](https://glama.ai/mcp/connectors/com.twinethos/lite/badges/score.svg)](https://glama.ai/mcp/connectors/com.twinethos/lite)

This repository holds this page, its security policy, the licence and the logo; there is no server code or data here.
TwinEthos is one hosted MCP server at two addresses, with the same tools and answers at both: `https://api.twinethos.com/mcp` signs you in
with GitHub, and `https://api.twinethos.com/lite/mcp` needs no sign-in and has lower limits. In the official MCP Registry the first is
[`com.twinethos/guardrails`](https://registry.modelcontextprotocol.io/v0.1/servers/com.twinethos%2Fguardrails/versions/latest) and the second [`com.twinethos/lite`](https://registry.modelcontextprotocol.io/v0.1/servers/com.twinethos%2Flite/versions/latest).

## Install

- **VS Code:** [Install in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522twinethos%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fapi.twinethos.com%252Fmcp%2522%257D). VS Code asks you to confirm the install. Then send any message in Copilot
  Chat (agent mode): VS Code starts the new server, and a browser opens the first time. Sign in with GitHub there. On
  Windows, or in any VS Code: run *MCP: Add Server* from the Command Palette, choose HTTP and paste `https://api.twinethos.com/mcp`.
- **Claude Code:** run this once, in any terminal:

  ```
  claude mcp add --transport http --scope user twinethos https://api.twinethos.com/mcp
  ```

- **Copilot CLI:** run this once:

  ```
  copilot mcp add --transport http twinethos https://api.twinethos.com/mcp
  ```

  Then, in Copilot CLI, run `/mcp auth twinethos` and sign in with GitHub in the browser it opens.

Other editors, API keys for CI ([Request MCP access](https://www.twinethos.com/docs/quickstart/#request)) and how to check it's
connected: [the quickstart](https://www.twinethos.com/docs/quickstart/).

## Without sign-in

The server address (streamable HTTP, no authentication): `https://api.twinethos.com/lite/mcp`. The same tools, with fewer calls an hour, shorter pages and a daily number of whole rules: [the limits](https://www.twinethos.com/docs/ai-assistants/#limits). TwinEthos is in Claude's connector directory: [open the listing](https://claude.ai/directory/twinethos) and choose Connect. ChatGPT, Cursor, VS Code and other assistants: [TwinEthos in AI assistants](https://www.twinethos.com/docs/ai-assistants/).

## How it works

TwinEthos MCP provides your coding agent with technology signals related to AI laws, what rules apply and the suggested guards your code should have. You can use TwinEthos tools during design, code development, QA tests or code level audits.

TwinEthos MCP serves the context data layer, read-only: the same question gets the same rules from the same data. They return what to look for in code: file globs, SDK calls, data flows, settings and missing artifacts. TwinEthos never receives your code.

## GitHub sign-in

Sign-in uses short-lived tokens that your editor keeps and renews; we keep your GitHub account id, name, email, your
market and when you accepted which terms, never a GitHub password or token (see the terms' Privacy section).

## The MCP tools

All tools are read-only.

| Tool | Returns |
| --- | --- |
| `laws_that_apply` | Which AI laws exist or apply for a feature in given places, for a question in chat: the feature or its area in plain words (chat, chatbot, companion, hiring, HR, credit scoring, insurance, health, deepfake, or a law's own word such as profiling; a sector word such as hiring also lists every law limited to that sector, and the mapping is named), the places as ISO codes (US-CA, US-NY, EU). The answer is review_checklist's view: laws for any client: each binding law that applies, the laws aimed at the feature or sector asked about first, in force first within them, with its name, places, status, why it applies and its rules (title, citation, when it applies, official link), no guards; the first page names every law, and, when no sector was named, the laws for other sectors only, each marked; per place, how many AI laws TwinEthos tracks there and those it judged out of scope, with the reason; several places give one list, each law once. |
| `review_checklist` | In a chat app (Claude.ai, Claude Desktop, ChatGPT) the default is view: laws, the answer to "which laws apply": each binding law that applies, in force first, with its name, status, why it applies and its rules (title, citation, when it applies, official link), no guards; the first page names every law, and next.laws says how many are left. An app the server cannot tell gets the same; a coding client that names itself (Claude Code, VS Code, Cursor, Copilot, the GitHub Action) gets view: overview by default, and an explicit view always wins. view: overview is a short answer that fits in the chat: the controls that apply, ranked by where binding law on them is in force, each with its rule count per lane and where its law is in force or coming; the rules limited to sectors you did not name, counted by sector (name the app's sectors to add them); and the exact calls for the records of the top controls (conditions) and the full text (get_rules). view: full gives the detectors to apply, most-exposed first (binding law, then standards, then recommended guardrails): the citation, who each duty applies to, whether code can show it, and the concrete sources, sinks, settings, and patterns to look for. Paged: call again with next_offset until it is absent. compact: true gives one record per rule with every critical field whole and no detector definitions, best for smaller models; the guard that a control's rules share comes once per page (guards), named by each record's guard_ref. A rule whose own fix narrows or replaces that shared guard says so (overrides_guard), and its own fix and specifics come first. Start every review here. |
| `get_rule` | One rule in full: citation, official URL, retrieval date, verbatim text for government-edict sources (never licensed standards text) with the terms it is reproduced on and any notice they require, who it applies to, lifecycle, and for recommended guardrails the incident evidence; and the code level, its detectors and the guard to add, which a chat app, or an app the server cannot tell, gets only with include_guard: true (the answer names what it left out and the call). An anchor without its text says so (text_omitted) and why. With jurisdictions, the record for those places only: their own dates, threshold, citations and official text, whole, and the places left out named. In a chat app a record longer than about 49,000 characters comes on pages, nothing left out: page 1 the rule with every citation and its official link, then the official text; the answer gives the call for the next page. |
| `get_rules` | Several rules in one call, each the same whole record get_rule returns, in the order given; ids not in the corpus are listed in unknown, never left out. |
| `find_rules` | Rule summaries matching a jurisdiction (ISO codes such as EU or US-CA; US matches every state, and an EU member state such as IT also matches EU law), integration pattern, control condition, enforceability tier, or free text. Binding law first. A page ends before about 7,000 characters, whole rows only, so it fits in the chat. |
| `get_condition` | A control condition or family with computed convergence: which authorities address it, where binding law is in force, and which recommended guardrails build on it. |
| `list_guardrails` | TwinEthos recommended guardrails (opinion, not law), filtered by set or class, each with a computed evidence grade: whether law on the same control is in force or coming and where, the standards that recommend it, and graded incidents (AI incidents, with automated decisions that were not AI counted apart). |
| `build_plan` | Fix once, cover many jurisdictions: by default the same ranked overview of controls as review_checklist; with view: full and conditions, each control's whole entry: the applicable items grouped by control, so each entry is one guard to add, the rules it addresses, and where binding law on it is in force or coming. A rule whose own fix narrows or replaces the guard is marked (overrides_guard), carries its own fix, and is counted apart. Ranked by reach; paged by next_offset. |
| `coming_into_force` | Binding obligations that start applying soon, by date, each with its law, citation and (for a coding client that names itself, or with include_guard: true) the guard to add. |
| `recently_in_force` | Binding obligations that started applying recently, newest first, each with its law, citation and (for a coding client that names itself, or with include_guard: true) the guard to add. |
| `changes_since` | What changed on or after a date for the controls you name: rule changes since then, plus rules authored and official sources re-captured since then. With no control named, nothing is looked up, and the answer says how to get the ids. |

## Slash commands

In Copilot Chat (agent mode), type `/mcp.` and pick a TwinEthos command; each asks for the feature and the market, both
optional:

- `/mcp.twinethos.laws_for_feature`: What AI laws apply to this feature (a short, ranked answer)
- `/mcp.twinethos.check_ai_feature`: Check this app's AI feature against the law (a review with file:line evidence)
- `/mcp.twinethos.guards_to_build`: Which guards to build first, and what starts applying soon

In Claude Code the same commands are `/mcp__twinethos__laws_for_feature` and so on.

## Links

- [Quickstart](https://www.twinethos.com/docs/quickstart/)
- [How to use TwinEthos](https://www.twinethos.com/docs/how-to-use/)
- [Terms](https://www.twinethos.com/terms/)
- [Privacy](https://www.twinethos.com/terms/#privacy)

## Not legal advice

Informational data only — not legal advice. Rules are not reviewed by a lawyer one by one (the terms and this notice cover the data); recommended guardrails (tier recommended_guardrail) are TwinEthos's opinion, not law. Detection findings are evidence, not legal conclusions. Terms: https://www.twinethos.com/terms/

© FloatingKey LLC. The files in this repository (this README, the security policy and the logo) are under the MIT
licence (`LICENSE`); the TwinEthos service and the data it returns are not, and are provided under the
[TwinEthos Terms](https://www.twinethos.com/terms/).
