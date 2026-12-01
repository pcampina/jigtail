# Roadmap

Plane project: **JigTail** (`JIG`), https://plane.campina.dev/solodev/projects/085c64fd-cbac-4a05-9e58-9292dfa92ed1/issues/

**Open work does not live in this file.** It lives in **Plane**, project **JigTail** (ids `JIG-n`). This file is the index to it, for people and for AI agents: how to read Plane, what each module covers, and a dated snapshot for when Plane cannot be reached. **If this file and Plane disagree, Plane wins.**

## Reading and writing it

- **From Claude Code**: the `plane` MCP server (user scope) and the `/plane` skill, which has the rules for filing a gap (module, labels, priority) and for refreshing the snapshot below. Never record new work as a checkbox in a markdown file.
- **Connecting it** on a new machine: create a Personal Access Token in Plane (Profile settings), then

  ```sh
  claude mcp add --scope user --transport stdio plane \
    --env PLANE_API_KEY=<token> \
    --env PLANE_WORKSPACE_SLUG=solodev \
    --env PLANE_BASE_URL=https://plane.campina.dev \
    -- uvx plane-mcp-server stdio
  ```

- **In a browser**: https://plane.campina.dev/solodev/projects/085c64fd-cbac-4a05-9e58-9292dfa92ed1/issues/ ; one item is `https://plane.campina.dev/solodev/browse/JIG-n/`.

## Modules

| Module | What it covers | Open on 2026-11-30 |
| --- | --- | --- |
| **Release checks** | What has to be verified by hand before a release. | 1 |

## Snapshot

Open work items on **30 November 2026**, by module, most urgent first. A convenience for agents without the `plane` server; refresh it with the `/plane` skill.

<!-- snapshot:start -->

### Release checks

| Id | Title | Priority |
| --- | --- | --- |
| [JIG-1](https://plane.campina.dev/solodev/browse/JIG-1/) | Run the manual smoke test before a release | Medium |

<!-- snapshot:end -->

