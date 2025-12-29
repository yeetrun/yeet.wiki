# Repository Guidelines

## Project Structure & Module Organization
- `Home.md`: wiki landing page and table of contents.
- `_Sidebar.md`: navigation sidebar for wiki pages.
- `Quick-Start.md`: shortest path to a working install.
- `Installation.md`: install and bootstrap details.
- `CLI-Overview.md`: command model and global flags.
- `Yeet-CLI.md`: yeet command reference.
- `Catch-CLI.md`: catch binary flags and RPC command reference.
- `Workflows.md`: common usage patterns and examples.
- `Networking.md`: network modes and flags.
- `Service-Types.md`: supported payload types and behaviors.
- `Configuration-and-Prefs.md`: prefs file and environment variables.
- `Data-Layout.md`: on-host filesystem layout.
- `Troubleshooting.md`: common failures and fixes.
- `Development.md`: local dev notes.
- `FAQ.md`: short Q/A.

## Build, Test, and Development Commands
- None. This is a Markdown-only wiki.

## Coding Style & Naming Conventions
- Use plain Markdown and keep examples short and copy-pastable.
- Prefer `<placeholders>` for hostnames, service names, and paths.
- Do not include secrets, tokens, private URLs, or personal identifiers.
- Keep content consistent with the CLI behavior in the main repo.

## Testing Guidelines
- N/A (docs only). Manually sanity-check commands against current CLI flags.

## Commit & Pull Request Guidelines
- Keep commits focused (e.g., "docs: add quick start" or "docs: document yeet run flags").
- When user-facing CLI behavior changes, update the wiki in the same work session.

## Configuration & Environment
- No runtime configuration. The wiki should document configuration found in the main repo.
