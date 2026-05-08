# zed-mcp-extension skill

Generates complete Zed editor extensions that bridge remote HTTP MCP servers into Zed's context server system via `mcp-remote` as a stdio-to-HTTP bridge.

## What it does

Zed only supports stdio-based MCP servers. This skill builds a thin Rust/WASM extension that installs `mcp-remote` (npm) and spawns it as a subprocess, bridging Zed's stdio expectations to any remote HTTP MCP endpoint — no custom Node.js code needed.

## When it triggers

Trigger this skill when the user wants to:

- Create a Zed extension for any remote MCP server
- Integrate an MCP tool into Zed as a context server
- Build a Zed extension involving npm packages, WASM, or context servers

Trigger even when the user doesn't mention "mcp-remote" or "stdio bridge" by name.

## Supported patterns

| Pattern | Description |
|---|---|
| Bearer header auth | API key passed as `Authorization: Bearer` header |
| Query param auth | API key appended to URL as `?token=KEY` |
| No auth | Public MCP servers requiring no credentials |
| User-configurable URL | Self-hosted servers where the URL is a user setting |
| Multi-field settings | Multiple independent settings (e.g., `api_key` + `team_id`) |

## Generated file structure

```
project-root/
├── extension.toml
├── Cargo.toml
├── Cargo.lock
├── src/<snake_case_name>.rs
├── configuration/
│   ├── default_settings.jsonc
│   └── installation_instructions.md
├── .github/workflows/release.yml
├── .gitignore
├── README.md
└── LICENSE
```

## Files in this skill

| File | Purpose |
|---|---|
| `SKILL.md` | Full implementation guide — architecture, API facts, all patterns, CI/CD, build steps |
| `references/rust_template.md` | Copy-paste Rust template with CHANGEME markers for every customization point |
| `evals/evals.json` | Test cases covering the main patterns + a negative trigger case |

## Key implementation facts

- Rust extension compiles to `cdylib` WASM (`wasm32-wasip1` target)
- npm functions are top-level in the `zed` module (`zed::npm_install_package`, etc.) — there is no `zed::npm` namespace
- `Command.env` is `Vec<(String, String)>` (tuples), not a HashMap
- Installed binaries are always at `node_modules/.bin/<name>` — there is no `npm_package_installed_path` function
- Always call `zed::make_file_executable` on non-Windows before executing the binary
- The settings preservation pattern must be applied to avoid overwriting the user's saved API key on reconfiguration

## Notes

- Written against `zed_extension_api = "0.7.0"`. Check [docs.rs/zed_extension_api](https://docs.rs/zed_extension_api/) for the version that matches your Zed release.
- `mcp-remote` version is currently pinned to `0.1.29`. Verify the latest version on npm before publishing a new extension.
- Commit `Cargo.lock` — these extensions are application-style deliverables, not reusable libraries.

## Reference implementations

- **exa-labs/zed-exa-mcp-extension** — canonical mcp-remote bridge example
- **akbxr/zed-mcp-server-context7** — settings preservation pattern
