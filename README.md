# Excalidraw Sketch

English · [Simplified Chinese](README.zh-CN.md)

Turn a UI idea into a sketch or a code path into a flowchart.

**[Open Excalidraw](https://excalidraw.com/)** · [Install the skill](#install-the-skill)

## Interface navigation showcase

Two versions made with this skill. Click a preview to see it at full size.

### V1 · Trace by segment

Choose destinations and start the next segment from a screen in the flow.

[![V1 shows a destination picker and two segments of the navigation flow](examples/interface-flow-v1.png)](examples/interface-flow-v1.png)

### V2 · Browse the path

Browse the path and trace again from the selected screen.

[![V2 shows screen cards, a selected node, and the path after tracing from it](examples/interface-flow-v2.png)](examples/interface-flow-v2.png)

## UI prototype

The spring release is selected in the sidebar. Its detail pane shows the current stage and the launch checklist.

![Release planner with v2.4 selected, verification in progress, and three launch checks](examples/release-plan.en.png)

## Flowchart

A failed smoke test sends the build back for a fix and another run. A passing build moves on to the rollback plan check and release.

![Release checks with pass and fail branches and a loop back to smoke testing](examples/release-checks.en.png)

## Install the skill

### 1. Ask your agent to install it (easiest)

Copy this prompt and send it to your agent.

> Please install this skill for me from <https://github.com/jianhuagao/excalidraw-sketch>.

### 2. Install it manually

Codex discovers the skill in this repository. To use it elsewhere, copy the entire [skill directory](.agents/skills/excalidraw-sketch/) into the project's `.agents/skills/` or your personal `~/.agents/skills/` (`%USERPROFILE%\.agents\skills\` on Windows), then start a new session.

## Use in Codex

The default instructions are in English. To use the Chinese edition, ask for `SKILL.zh-CN.md` when invoking the skill.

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

New drawings and revisions come as editable `.excalidraw` files. Ask for a PNG, SVG, or in-chat preview when you want one.

Drag a source file into the editor to move a node or change a label. Bound arrows follow their nodes. Save the scene as `.excalidraw` and send it back to discuss a branch or revise the design. The examples use native handwriting fonts and light hatching to mark states. Local CLI rendering requires no Excalidraw+ account. [Setup and fonts](.agents/skills/excalidraw-sketch/references/setup.md)
