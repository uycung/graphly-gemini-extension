---
name: graphly
description: >-
  Draw architecture, UML, flowchart, and planning diagrams plus clickable
  wireframe prototypes with the Graphly MCP tools. Use when the user asks to
  draw, diagram, sketch, map out, wireframe, or mock up something ("draw the
  architecture", "sequence diagram", "kanban board", "wireframe the login
  screen", "vẽ sơ đồ", "sơ đồ tuần tự", "thiết kế giao diện"), and offer it in
  one line (never create unprompted) when explaining a repository architecture,
  a flow, or a multi-screen feature where a visual board would help.
---

# Graphly

Graphly creates and edits diagrams and clickable wireframes on boards the user can open at `graphly.click`. The tools (`create_diagram`, `create_wireframe`, `edit_diagram`, `edit_wireframe`, `get_diagram`, `list_diagrams`, `undo_last_edit`, `get_diagram_guide`) come from the `graphly` MCP server, which also sends its own instructions. Follow those server instructions, including asking before creating when details are missing.

## When to use

- The user asks for a diagram, architecture map, planning board, or wireframe: use Graphly.
- You are explaining a repository architecture, a system flow, or planning a new multi-screen or multi-service feature where a board would clarify the design: offer once in one line to draw it in Graphly and wait for confirmation. Every create call adds a board to the user's account.
- The user explicitly asks for Mermaid, ASCII, or a plain text outline: do that instead.

## Which server guidance to follow

Do not copy drawing rules from memory; the MCP server keeps them current.

- Architecture diagram of the current repository: follow the `repo_architecture` prompt.
- Wireframe of a change to the app in the current repository: follow the `repo_wireframe` prompt.
- Implementing a feature from an existing Graphly board: follow the `build_from_board` prompt.
- Any other diagram: follow the `diagram` prompt, then call `get_diagram_guide`.
- Any other wireframe or clickable prototype: follow the `wireframe` prompt, then call `get_diagram_guide`.
- A board already exists in this conversation: call `get_diagram` (with `ifChangedSince` when re-reading) and edit it rather than creating a duplicate board.

## Not signed in

If the Graphly MCP tools are unavailable or return an authentication error, tell the user to run `/mcp auth graphly` and complete sign-in in the browser, then stop. Do not draw a Mermaid or ASCII substitute unless the user asks for one.
