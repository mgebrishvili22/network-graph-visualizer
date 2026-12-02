# Network Graph Visualizer

An interactive editor for network graphs. Load or build a network, arrange it with different layouts, filter it by community or node type, inspect any node, and save the result back to browser storage or a JSON file.

Built with **React + TypeScript + Vite** on top of **React Flow (`@xyflow/react`)**, with **Recharts** for the summary statistics.

## Features

- **Graph editing** — create nodes and edges through dialogs, edit node metadata, delete with confirmation.
- **Custom edges** — labelled, styled connections instead of the default straight lines.
- **Four layouts** — force-directed, circular, grid, and random, with adjustable spacing.
- **Filtering** — narrow the view by community, node type, and other node attributes.
- **Node inspector** — a detail panel showing the selected node's data, influence score, and connections.
- **Community model** — nodes carry a community id, a colour, an influence score, and a "central node" flag; the sidebar summarises per-community counts.
- **Persistence** — save/load to `localStorage`, plus JSON import/export for sharing a graph.
- **Statistics** — charts for community sizes and network composition.

## Tech stack

| Layer | Technology |
| --- | --- |
| UI | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| Graph | `@xyflow/react` (React Flow) |
| Routing | React Router |
| Charts | Recharts |
| Persistence | localStorage + JSON files |

## Getting started

```bash
bun install
bun run dev
```

With npm:

```bash
npm install
npm run dev
```

## Scripts

| Command | Description |
| --- | --- |
| `bun run dev` | Start the dev server |
| `bun run build` | Production build |
| `bun run preview` | Preview the build |
| `bun run lint` | Lint |

## Project structure

```
src/
  components/
    NetworkGraph.tsx              React Flow canvas
    NetworkView.tsx               composition root: canvas + panels
    AddNodeDialog.tsx             create a node
    EditNodeDialog.tsx            edit node metadata
    CreateEdgeDialog.tsx          connect two nodes
    CustomEdge.tsx                labelled edge renderer
    NetworkFilter.tsx             filter controls
    NetworkLayoutControls.tsx     layout picker (force / circular / grid / random)
    NetworkPersistenceControls.tsx save, load, import, export
    NodeDetailPanel.tsx           selected node inspector
    NetworkDataSidebar.tsx        community summary
    layout/                       app shell and responsive navigation
  types/network.ts                node, edge, and community types
  utils/persistence.ts            localStorage and JSON serialisation
  pages/                          graph page and 404
```

## Notes

- The data model is generic: it fits social graphs, citation networks, org charts, or infrastructure maps.
- No backend is required — the app is fully client-side.
