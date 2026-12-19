# Graphly Extension for Gemini CLI

Create, read, and edit architecture diagrams, flowcharts, UML diagrams, planning boards, and clickable wireframe prototypes in [Graphly](https://graphly.click/) directly from Gemini CLI.

## Install

```bash
gemini extensions install https://github.com/uycung/graphly-gemini-extension
```

Then start Gemini CLI and sign in to your Graphly account via OAuth 2.1:

```text
/mcp auth graphly
```

Your browser opens to sign in to Graphly and approve access. No API key or local proxy is needed.

## What this extension includes

- **Remote MCP server (`https://graphly.click/mcp`)**: Connects over Streamable HTTP (`httpUrl`) with OAuth 2.1 Dynamic Client Registration.
- **Context (`GEMINI.md`) and `graphly` skill (`skills/graphly/SKILL.md`)**: Guides Gemini CLI on when to reach for Graphly, which server-maintained prompt and diagram guide to follow, and when to edit an existing board instead of creating a duplicate.

## Capabilities

- **Diagrams**: System architecture, flowcharts, sequence/class/state/ER UML diagrams, mind maps, Gantt timelines, Kanban boards, and journey maps.
- **Wireframes**: Multi-screen web and mobile clickable wireframe prototypes, including mirroring an existing repository's UI before implementing a new feature.
- **Plan and build from boards**: Read a Graphly board link as a living spec, detect edits made in the Graphly editor between turns, and undo the latest MCP edit when needed.

## Example prompts

- "Draw an architecture diagram of this repository in Graphly"
- "Create a checkout flowchart with Cart, Payment, and Order confirmation in Graphly"
- "Wireframe a mobile login and onboarding flow in Graphly"
- "Build this feature from my Graphly board: https://graphly.click/..."

## Server tools and prompts

Tools (`create_diagram`, `create_wireframe`, `edit_diagram`, `edit_wireframe`, `get_diagram`, `list_diagrams`, `undo_last_edit`, `get_diagram_guide`) and workflow prompts (`diagram`, `wireframe`, `build_from_board`, `repo_architecture`, `repo_wireframe`) are served directly by `https://graphly.click/mcp` so updates apply automatically without upgrading this extension.

## Links

- Website: https://graphly.click/
- MCP documentation: https://graphly.click/docs/mcp/
- Privacy policy: https://graphly.click/privacy
- Terms of service: https://graphly.click/terms
- Support: https://graphly.click/contact

## License

MIT
