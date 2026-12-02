# Excalidraw Sketch

English · [Simplified Chinese](README.zh-CN.md)

Sketch a UI from a description or trace a code path as a flowchart. New drawings and revisions are delivered as editable `.excalidraw` files. Ask for a PNG, SVG, or in-chat preview when you want one. Move a node, change a label, or send the scene back to discuss a branch or revise the design.

## UI prototype

The spring release is selected in the sidebar. Its detail pane shows the current stage and the launch checklist.

![Release planner with v2.4 selected, verification in progress, and three launch checks](examples/release-plan.en.png)

[Editable UI prototype](examples/release-plan.en.excalidraw)

## Flowchart

A failed smoke test sends the build back for a fix and another run. A passing build moves on to the rollback plan check and release.

![Release checks with pass and fail branches and a loop back to smoke testing](examples/release-checks.en.png)

[Editable flowchart](examples/release-checks.en.excalidraw)

## Use in Codex

Codex discovers the skill in this repository. To use it elsewhere, copy the entire [skill directory](.agents/skills/excalidraw-sketch/) into the project's `.agents/skills/` or your personal `~/.agents/skills/` (`%USERPROFILE%\.agents\skills\` on Windows), then start a new session. The default instructions are in English. To use the Chinese edition, ask for `SKILL.zh-CN.md` when invoking the skill.

| Try asking | Result |
| --- | --- |
| “Use $excalidraw-sketch to install the drawing tools.” | Missing components are installed, and CLI, browser, and MCP availability are checked. |
| “Sketch a release planner with a version selector and a checklist.” | An editable `.excalidraw` file. |
| “Trace the current build logic and give me a flowchart.” | An editable diagram of the request, execution path, and state changes in the code. |
| “Here is my proposed flow. Does it match the code?” | An explanation of the attached scene or screenshot, including discrepancies and open questions. |
| “The worker writes the final status. Fix that path.” | A revised scene with the affected branches and bindings updated. |
| “I moved the version list. Add an Archive button to the selected version.” | A revised `.excalidraw` file based on your latest layout. |
| “Implement the UI from my revised scene.” | Changes to the target application using the attached design and the project's existing components. |
| “Compare these two versions” or “Export this as SVG.” | A review of the visible changes or an image in the requested format. |

## Edit and render

Drag a source file into the editor. Labels stay editable and bound arrows follow their nodes. Save the scene as `.excalidraw` to continue the discussion. The examples use native handwriting fonts and light hatching to mark states. Local CLI rendering requires no Excalidraw+ account. [Open Excalidraw](https://excalidraw.com/) · [Setup and fonts](.agents/skills/excalidraw-sketch/references/setup.md)
