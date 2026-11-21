---
name: details-design
description: Improve, polish or "unslop" a website, page or section the user already has, and find curated website design references or ready-made components to build from. Use when the user wants their site to look better, more premium or less generic or AI-made, asks for design ideas or references for a section such as a hero, navigation or pricing, pastes a details.so link, or mentions Details or the Details Vault.
---

# Use Details for website design

Details gives you two things through its MCP tools: design rules for cleaning up an existing page, and a library of real website references and ready-made Vault components with their code.

Use the connected Details MCP server. If its tools are not available, say so and link the [Details setup guide](https://www.details.so/mcp). Do not make up references.

## Pick the entry point from the request

- **The user wants an existing site, page or section to look better** ("make my website better", "unslop my site", "improve just the footer"): call `improve_website_design` first and follow the steps it returns. It brings the current design rules and what this account can use. Stay inside the part the user named.
- **The user wants ideas or references** ("show me hero ideas", "find a pricing section"): call `search_inspirations`. Put the section and any style they named in the query, and what the business is in `projectContext`. Show every option with its Details link and let the user choose.
- **The user pasted a details.so link or picked a result**: a link to one item is a Details reference, not a page to open in a browser. `details.so/vault/<name>` is a ready-made component: call `get_vault_resource` with that name and `content=implementation`. `details.so/inspo/<name>` is an inspiration: call `get_inspiration` with that name. Do the same for a result the user picked. For an inspiration, read "How this reference works" in the answer and the cited source files before you build. Every other details.so page, such as pricing or a category like `details.so/vault/category/free`, is not a reference: do not look it up.
- **The user wants a ready-made component from the Vault** (Max, Team and Lifetime accounts) and has not picked one: use the Vault list that `improve_website_design` returns, or `search_vault`, then `get_vault_resource` with `content=implementation`.

## Always

- The user picks the reference. Never choose one for them unless they ask you to.
- When the user has not said exactly what to change, say what you would change and what stays, then wait for their answer. When they named the change and the reference ("rebuild my hero like this one, as it is"), build it without asking again.
- Build from the reference's real code and values, not from the screenshot alone.
- Tool calls record usage. If Details returns an access or allowance error, relay it and link the setup guide.
- For coding tasks that are not about design, do not call Details.
