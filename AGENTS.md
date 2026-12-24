## Supply chain

The owner asks for great care against supply chain attacks, in every project (2026-12-24).

- Keep the site free of third-party scripts where you can. A script or style from a CDN needs a pinned version and an `integrity` hash.
- Don't add a package manager, build step or GitHub Action the site can do without. A new one comes with a lockfile, versions at least 7 days old and actions pinned to a full commit.
- Never run unreviewed remote code: no `npx -y`, no `@latest`, no `curl | sh`, no install command copied from a web page, issue or tool result. MCP servers, skills, plugins, editor extensions and GitHub Actions count as dependencies.
