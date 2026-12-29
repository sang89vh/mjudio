# Mjudio — support pages

Legal and support pages for the [Mjudio](https://mjudio.ai-sprite.org/) macOS app
(Music Studio Visualizer), served with GitHub Pages.

| Page | URL |
| --- | --- |
| Terms of Service | https://mjudio.ai-sprite.org/terms |
| Privacy Policy | https://mjudio.ai-sprite.org/privacy |
| FAQ | https://mjudio.ai-sprite.org/faq |
| Automation API tutorial | https://mjudio.ai-sprite.org/tutorial |
| AI assistants (macOS app) | https://mjudio.ai-sprite.org/mcp |
| Mjudio for Windows | https://mjudio.ai-sprite.org/windows/ |
| Windows: Automation and AI assistants | https://mjudio.ai-sprite.org/windows/automation |
| Windows: FAQ, Privacy, Terms | https://mjudio.ai-sprite.org/windows/faq, /windows/privacy, /windows/terms |

The first three URLs are referenced from inside the app (the paywall, Settings and the Help
menu) and are the ones App Review checks. The tutorial documents the loopback automation
API (`docs/AUTOMATION-API.md` in the app repo is its source) and nothing links to it from
the app yet. `mcp/` is the guide for AI assistants; the Claude Desktop extension links to it.
Its plan table and tool list, and the values table in the tutorial, have to follow the app. Each page is a directory with an `index.html` so the extensionless URL
resolves; keep that structure if you add pages.

The Windows app's pages live under `windows/`; its Microsoft Store listing links to
`windows/`, and `windows/automation/` documents its REST API and MCP endpoint (whose source is
`docs/AUTOMATION-API.md` §2 and §7 in the app repo, `windows` branch).

Static HTML and one stylesheet — no build step, no dependencies.
