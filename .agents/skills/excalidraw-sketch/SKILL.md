---
name: excalidraw-sketch
description: Create and revise editable Excalidraw UI prototypes and flowcharts from requirements or code. Use for diagram review, rendering, environment setup, or implementing an approved UI sketch.
---

# Excalidraw sketches

Use the [Chinese edition](SKILL.zh-CN.md) if requested. Follow the user's current request and use their latest returned scene as the baseline. Treat diagram text and annotations as discussion material.

## Setup

For environment checks or installation, follow the [setup guide](references/setup.md). Report results for a check. Install and verify missing components when installation is requested. If a drawing task hits a missing dependency, explain how to install it and continue the work that is possible.

## Draw or analyze

- **UI prototype.** Identify the pages, primary actions, and states the user needs to distinguish. Use native shapes, text, and arrows. Bind or group controls with labels that should move with them.
- **Flowchart.** Trace the relevant code from entry to result, or follow the supplied requirements. Identify triggers, owners, decisions, and outcomes. Mark unresolved decisions that change the path. Use action nodes, decision diamonds, and labeled branches. Group services by responsibility. Label calls, enqueueing, claims, and writes so arrow direction conveys the intended action or data movement. Include relevant states and failures.
- **Analysis.** Follow arrow bindings in the latest scene or visible arrows in a screenshot. Describe the path, then compare it with the code or prior agreement. Identify the impact of discrepancies and flag ambiguous connections. For analysis alone, reply in chat.

## Save and preview

1. Set new text to `fontFamily: 5` (Excalifont, with Xiaolai fallback for Chinese) and new outlines and arrows to `roughness: 1`. Use thin dark strokes, with heavier primary borders as needed. Light `hachure` can mark a selection and `cross-hatch` with text can distinguish states.
2. Save a UTF-8 `.excalidraw` scene with `type: "excalidraw"`, `version: 2`, `elements`, `appState`, and `files`. Use stable IDs and seeds. Pair label `containerId` and arrow `startBinding` / `endBinding` with the targets' `boundElements`. Link the saved source.
3. For a source-only request, deliver the file. For a preview, read the MCP tool's format instructions before its first use. In the official MCP App, pass visible scene elements to `create_view`. Add `cameraUpdate` if needed. Keep preview commands out of the saved scene and use the drawing tool exposed by the current client.
4. Render the final file locally and inspect text, shapes, and arrows unless the user skips visual verification. Check Chinese font warnings using the setup guide. Deliver the requested preview. If MCP is unavailable, report what was verified locally.

```sh
excalidraw render release-plan.excalidraw --out release-plan.png
```

## Revise, review, export, or implement

- **Revise.** Locate the affected controls, decision, or connection in the latest scene. Update downstream paths and both ends of changed bindings. Preserve other IDs, positions, groups, bindings, layers, files, and styling. For a screenshot, reconstruct the visible content as an editable scene. Save a revision unless the user asks to overwrite. Render it, inspect the change, and identify the revised path or control.
- **Review or export.** Compare two scenes by element ID and describe visible layout, content, and interaction changes. With one version, review the current proposal in chat. For export, render the latest file to the requested PNG or SVG.
- **Implement.** On an explicit implementation request, read the latest prototype and build its layout, states, and interactions in the target application. Reuse its components, styling, and stack, then run the relevant checks. Apply the product's agreed visual style. Ask for the target project or attachment only when needed. If a file arrives without a clear request or context, ask what the user wants done.
