<div align="center">

<img src="https://readme-typing-svg.demolab.com/api?font=Fira+Code&size=28&pause=1000&color=4A90E2&center=true&vCenter=true&width=700&lines=VectorShift+Pipeline+Builder;Visual+AI+Workflow+Composer;Drag.+Connect.+Analyze." alt="Typing SVG" />

<br/>

**Build AI pipelines visually. Validate them instantly.**

<br/>

![React](https://img.shields.io/badge/React_18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![ReactFlow](https://img.shields.io/badge/ReactFlow_11-FF0072?style=for-the-badge&logo=react&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python_3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-FF6B35?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

<br/>

![Demo Screenshot](Demo/image.png)

</div>

---

## What Is This?

VectorShift Pipeline Builder is a full-stack application that lets users visually compose AI workflows by dragging, dropping, and connecting nodes on an interactive canvas — similar in spirit to tools like LangFlow or ComfyUI.

Once a pipeline is built, clicking **Submit Pipeline** sends the graph to a FastAPI backend that:
- Counts nodes and edges
- Determines whether the pipeline is a valid **Directed Acyclic Graph (DAG)** using Kahn's topological sort algorithm
- Returns results instantly to the frontend

---

## Live Pipeline Flow

```mermaid
graph LR
    A([📥 Input]) -->|value| B([🤖 LLM])
    B -->|response| C([📤 Output])

    style A fill:#2E7D32,color:#fff,stroke:#1B5E20
    style B fill:#4527A0,color:#fff,stroke:#311B92
    style C fill:#AD1457,color:#fff,stroke:#880E4F
```

```mermaid
graph LR
    I1([📥 Input: name]) -->|name| T([📝 Text Node])
    I2([📥 Input: topic]) -->|topic| T
    T -->|output| L([🤖 LLM])
    L -->|response| O([📤 Output])

    style I1 fill:#2E7D32,color:#fff,stroke:#1B5E20
    style I2 fill:#2E7D32,color:#fff,stroke:#1B5E20
    style T  fill:#1565C0,color:#fff,stroke:#0D47A1
    style L  fill:#4527A0,color:#fff,stroke:#311B92
    style O  fill:#AD1457,color:#fff,stroke:#880E4F
```

---

## Architecture

```mermaid
graph TB
    subgraph Frontend ["⚛️ React Frontend (localhost:3000)"]
        TB[🧰 Toolbar<br/>DraggableNode × 9]
        CV[🎨 ReactFlow Canvas<br/>ui.js]
        ST[(🗄️ Zustand Store<br/>nodes · edges)]
        SB[🚀 Submit Button<br/>submit.js]
        BN[🔷 BaseNode<br/>Abstraction]
        N1[InputNode] & N2[OutputNode] & N3[LLMNode]
        N4[TextNode] & N5[FilterNode] & N6[MergeNode]
        N7[ConditionalNode] & N8[APINode] & N9[NoteNode]
    end

    subgraph Backend ["🐍 FastAPI Backend (localhost:8000)"]
        EP[POST /pipelines/parse]
        DAG[Kahn's Algorithm<br/>DAG Validator]
        RES["{num_nodes, num_edges, is_dag}"]
    end

    TB -->|drag & drop| CV
    CV <-->|read/write| ST
    SB -->|reads| ST
    BN --> N1 & N2 & N3 & N4 & N5 & N6 & N7 & N8 & N9
    SB -->|POST JSON| EP
    EP --> DAG --> RES -->|alert| SB
```

---

## Node Abstraction — Class Diagram

```mermaid
classDiagram
    class BaseNode {
        +id: string
        +label: string
        +icon: string
        +accentColor: string
        +fields[]
        +inputs[]
        +outputs[]
        +useState(initValues)
        +render()
    }

    class TextNode {
        +extractVars(text)
        +autoResize(ref)
        +dynamicHandles[]
    }

    BaseNode <|-- InputNode
    BaseNode <|-- OutputNode
    BaseNode <|-- LLMNode
    BaseNode <|-- TextNode
    BaseNode <|-- FilterNode
    BaseNode <|-- MergeNode
    BaseNode <|-- ConditionalNode
    BaseNode <|-- APINode
    BaseNode <|-- NoteNode

    note for TextNode "Special: auto-resizes\nand parses {{variables}}"
```

---

## Submit Flow — Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Canvas as ReactFlow Canvas
    participant Store as Zustand Store
    participant Submit as Submit Button
    participant API as FastAPI /pipelines/parse
    participant DAG as DAG Validator

    User->>Canvas: Drag & connect nodes
    Canvas->>Store: addNode / onConnect
    User->>Submit: Click "Submit Pipeline"
    Submit->>Store: Read nodes & edges
    Store-->>Submit: [ nodes[], edges[] ]
    Submit->>API: POST { nodes, edges }
    API->>DAG: Build adjacency list
    DAG->>DAG: Kahn's topological sort
    DAG-->>API: is_dag: true/false
    API-->>Submit: { num_nodes, num_edges, is_dag }
    Submit->>User: alert() with results
```

---

## Key Features

<details>
<summary><b>🔷 Node Abstraction System</b></summary>
<br/>

All nine nodes share a single `BaseNode` component. Defining a new node is pure configuration:

```jsx
export const FilterNode = ({ id, data }) => (
  <BaseNode
    id={id} data={data}
    label="Filter"     icon="🔍"
    accentColor="#E65100"
    fields={[
      { name: 'condition', label: 'Condition', type: 'text' }
    ]}
    inputs={[{ id: 'data' }]}
    outputs={[
      { id: 'passed', style: { top: '33%' } },
      { id: 'failed', style: { top: '67%' } },
    ]}
  />
);
```

`BaseNode` handles field state, handle rendering, and styling. **No boilerplate required.**

</details>

<details>
<summary><b>📝 Smart Text Node (Auto-resize + Variable Handles)</b></summary>
<br/>

**Auto-resize** — the node grows in width and height as you type.

**Variable handles** — typing `{{variableName}}` creates a live input handle:

```
Text: "Hello {{name}}"          Text: "Hello {{name}}, re: {{topic}}"

              ┌──────────────┐   ●─name──┌────────────────────────┐
              │ 📝 Text      │──●        │ 📝 Text                │──●
              │ Hello {{name}}│   ●─topic─│ Hello {{name}},        │
              └──────────────┘           │ re: {{topic}}          │
                                         └────────────────────────┘
```

Implemented using a `useRef` textarea with `scrollHeight` tracking and a live regex parser:
```js
const extractVars = (text) => {
  const re = /\{\{([a-zA-Z_$][a-zA-Z0-9_$]*)\s*\}\}/g;
  const seen = new Set();
  let m;
  while ((m = re.exec(text)) !== null) seen.add(m[1].trim());
  return [...seen];
};
```

</details>

<details>
<summary><b>🔬 DAG Validation — Kahn's Algorithm</b></summary>
<br/>

The backend checks for cycles using **Kahn's topological sort**:

```mermaid
flowchart TD
    A[Build adjacency list\nfrom edges] --> B[Compute in-degree\nfor every node]
    B --> C[Queue all nodes\nwith in-degree = 0]
    C --> D{Queue empty?}
    D -- No --> E[Pop node\nvisited += 1]
    E --> F[Decrement in-degree\nof all neighbors]
    F --> G{Any neighbor\nin-degree = 0?}
    G -- Yes --> H[Add to queue]
    H --> D
    G -- No --> D
    D -- Yes --> I{visited == total nodes?}
    I -- Yes --> J[✅ is_dag = true]
    I -- No --> K[❌ is_dag = false\nCycle detected]
```

```python
def check_is_dag(nodes, edges):
    in_degree = {n["id"]: 0 for n in nodes}
    adj = {n["id"]: [] for n in nodes}
    for edge in edges:
        adj[edge["source"]].append(edge["target"])
        in_degree[edge["target"]] += 1
    queue = deque(n for n in in_degree if in_degree[n] == 0)
    visited = 0
    while queue:
        node = queue.popleft()
        visited += 1
        for neighbor in adj[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)
    return visited == len(nodes)
```

</details>

<details>
<summary><b>🎨 Styling — Dark Theme</b></summary>
<br/>

| Token | Color | Used For |
|-------|-------|----------|
| `#0F1623` | ![#0F1623](https://placehold.co/12x12/0F1623/0F1623.png) Deep navy | App background |
| `#1C2536` | ![#1C2536](https://placehold.co/12x12/1C2536/1C2536.png) Dark navy | Toolbar, minimap |
| `#2D3748` | ![#2D3748](https://placehold.co/12x12/2D3748/2D3748.png) Slate | Node card background |
| `#4A90E2` | ![#4A90E2](https://placehold.co/12x12/4A90E2/4A90E2.png) Blue | Handles, edges, accent |
| `#E2E8F0` | ![#E2E8F0](https://placehold.co/12x12/E2E8F0/E2E8F0.png) Light grey | Primary text |

Each node type has its own header accent color for instant visual identification.

</details>

---

## Node Types

| Node | Icon | Inputs | Outputs | Fields |
|------|------|--------|---------|--------|
| Input | 📥 | — | `value` | Name, Type (Text/File) |
| Output | 📤 | `value` | — | Name, Type (Text/Image) |
| LLM | 🤖 | `system`, `prompt` | `response` | — |
| Text | 📝 | `{{variables}}` | `output` | Text (auto-resize) |
| Filter | 🔍 | `data` | `passed`, `failed` | Condition |
| Merge | 🔀 | `a`, `b` | `merged` | — |
| Conditional | ⚡ | `input` | `true`, `false` | Condition |
| API Call | 🌐 | `body` | `response` | URL, Method |
| Note | 📌 | — | — | Content |

---

## Project Structure

```
frontend_technical_assessment/
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── App.js               ← Root layout
│       ├── store.js             ← Zustand state (nodes, edges, actions)
│       ├── ui.js                ← ReactFlow canvas + drag-and-drop
│       ├── toolbar.js           ← Top node palette
│       ├── draggableNode.js     ← Draggable tile component
│       ├── submit.js            ← Submit + API integration
│       └── nodes/
│           ├── BaseNode.js      ← Shared abstraction ★
│           ├── inputNode.js
│           ├── outputNode.js
│           ├── llmNode.js
│           ├── textNode.js      ← Auto-resize + variable handles ★
│           ├── filterNode.js
│           ├── noteNode.js
│           ├── mergeNode.js
│           ├── conditionalNode.js
│           └── apiNode.js
│
├── backend/
│   └── main.py                  ← FastAPI + DAG validation ★
│
└── Demo/
    ├── image.png
    ├── sample-dag-pipeline.json
    ├── sample-cyclic-pipeline.json
    ├── sample-text-variables.json
    └── sample-branching-pipeline.json
```

---

## Getting Started

### Prerequisites
- **Node.js** 16+ and **npm**
- **Python** 3.8+ and **pip**

### Frontend
```bash
cd frontend
npm install
npm start
# → http://localhost:3000
```

### Backend
```bash
cd backend
pip install fastapi uvicorn
uvicorn main:app --reload
# → http://localhost:8000
```

> Both servers must run simultaneously for Submit Pipeline to work.

---

## API Reference

### `POST /pipelines/parse`

**Request**
```json
{
  "nodes": [
    { "id": "customInput-1", "type": "customInput", "position": { "x": 100, "y": 200 }, "data": {} }
  ],
  "edges": [
    { "source": "customInput-1", "target": "llm-1", "sourceHandle": "customInput-1-value", "targetHandle": "llm-1-prompt" }
  ]
}
```

**Response**
```json
{
  "num_nodes": 3,
  "num_edges": 2,
  "is_dag": true
}
```

---

<div align="center">

Built as part of the **VectorShift Frontend Technical Assessment**

</div>
