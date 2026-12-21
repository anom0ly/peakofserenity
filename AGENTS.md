# Peak of Serenity — repository instructions

Read README.md and STATUS.md before working. STATUS.md is a dated migration record; verify current repository and deployment configuration before relying on its status. Agree on designs for material changes before implementation unless explicitly delegated.

- Docusaurus/MDX site on Cloudflare Pages with Pages CMS; preserve guide layout, front-matter conventions and shared guide type definitions.
- Preserve existing URLs, redirects, talent import strings, podcast feed and contributor/CMS edits. When rerunning conversion, use the documented skip-existing workflow rather than overwriting edited content.
- Keep migration-mode behavior and production-only analytics/ads controls intact unless explicitly changing them.
- Use `npm ci` and `npm run build` for relevant changes; preview affected pages and report any warnings or manual checks.
- Do not copy private analytics/account configuration or credential values into documentation.
- Prepare PRs for maintainer review; do not merge or deploy without authorization.
