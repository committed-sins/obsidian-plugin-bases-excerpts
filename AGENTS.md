# Repository guidance

- Build and test with `npm ci` and `npm run check`.
- Keep vault targets in environment variables, outside versioned configuration.
- The internal plugin ID and installation directory are `bases-excerpts`; the display name is Bases Excerpts. The repository/package name stays `obsidian-bases-excerpts`. Plugin IDs must not contain `obsidian`.
- Announce the first local deployment before executing it. Repository setup has not deployed this plugin.
- Keep extraction, caching, and the formula value's Markdown renderer here. The optional Flexible table view belongs to Bases Formats; neither plugin may depend on the other. Keep private Bases APIs isolated in `src/compat.mjs`.
- Preserve the old `bases-amount-formatter` plugin until the user approves its separate cutover. Never reuse its ID.
- Always sign Git commits with the user's configured backend and key. Never bypass signing. If signing fails, leave files uncommitted.
- Verify each newly created commit's signature. If verification is blocked by local trust/verifier configuration, report that limitation without rewriting the signed commit.
- Write commit messages in English.
- Name branches created by AI tools `<tool>/<topic>`: the tool's own prefix, then two to four English words in kebab-case that say what the work is about, such as `save-backup`. Rename generated names such as `<tool>/project-thread-x7k2p9` before the first push.
