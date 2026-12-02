# Excalidraw setup

English · [Simplified Chinese](setup.zh-CN.md)

Check the host OS and client. Reuse working components and diagnose an existing MCP connection before reconfiguring it.

| Component | Check | When asked to install |
| --- | --- | --- |
| Node.js and CLI | Run `node --version`, `excalidraw --version`, and `excalidraw render --help`. | The CLI requires Node.js 22+. If necessary, install a supported Node.js LTS for the OS, then run `npm install -g @excalidraw/cli`. If global installation is restricted, test `npx --yes @excalidraw/cli --help` and report how the CLI is available. |
| Local browser | Locate Chrome, Chromium, Edge, or Firefox for CLI image export. | Pass `--browser-path` for a nonstandard location. If none is installed, use the OS package manager or an official installer and verify the executable. |
| Excalidraw MCP App | Find the drawing tools in the current session and call `read_me` to verify connectivity. In Codex, `codex mcp get excalidraw` shows registration. | Use the command below for Codex. In other hosts, add the same official HTTP service to the MCP client. For offline deployments, follow the official repository's local stdio instructions. |

```sh
codex mcp add excalidraw --url https://mcp.excalidraw.com
```

If the service name already points elsewhere, verify its identity before changing it. If a client reload is needed, report that the configuration is saved and reconnection is pending. Verify a call once tools appear.

Report the CLI version, browser availability, and MCP connectivity. If the user requests an export test, render a temporary scene with a Chinese label, a version number, a box, and an arrow and inspect the file. If they request an in-chat preview test, display the test scene via MCP. Report the result of each requested test.

**Chinese handwriting.** The CLI downloads and caches Xiaolai when first rendering Chinese. Export can succeed with a system-font fallback. Inspect the warnings and image. If needed, retry with a proxy, mirror, or `--fonts-url` pointing to the matching local fonts. Report any unverified font rendering.

The MCP App displays scenes in chat. The CLI renders local files without a workspace account. The separate `excalidraw mcp` subcommand accesses Excalidraw+ workspace tools and requires sign-in. [CLI installation](https://plus.excalidraw.com/docs/cli) · [Rendering and CJK fonts](https://plus.excalidraw.com/docs/cli/rendering) · [MCP App setup](https://github.com/excalidraw/excalidraw-mcp#install)
