# VectorShift Pipeline Builder — Demo

This folder contains demo assets and sample pipeline configurations for the VectorShift Pipeline Builder.

---

## Screenshot

`image.png` shows the running application with a basic **Input → LLM → Output** pipeline:

- **Toolbar** (top): All 9 draggable node types — Input, Output, LLM, Text, Filter, Note, Merge, Conditional, API Call
- **Canvas** (center): Three connected nodes forming a simple AI pipeline
- **Submit Pipeline** button (bottom): Sends the pipeline to the backend for analysis

---

## Demo Scenarios

### 1. Basic LLM Pipeline (`sample-dag-pipeline.json`)
A minimal three-node pipeline:
```
[Input] ──prompt──> [LLM] ──response──> [Output]
```
- Demonstrates node connection and DAG validation
- Backend response: `{ num_nodes: 3, num_edges: 2, is_dag: true }`

### 2. Text Node with Variables (`sample-text-variables.json`)
A pipeline using the Text node's dynamic variable feature:
```
[Input A] ──┐
            ├──> [Text: "Hello {{name}}, your query is {{query}}"] ──> [LLM] ──> [Output]
[Input B] ──┘
```
- Demonstrates auto-generated handles from `{{name}}` and `{{query}}` syntax
- Text node expands in width/height as content grows

### 3. Cyclic Pipeline — Non-DAG (`sample-cyclic-pipeline.json`)
A pipeline with a feedback loop:
```
[Input] ──> [LLM A] ──> [LLM B] ──> [Output]
                 ↑______________|
```
- Demonstrates cycle detection
- Backend response: `{ num_nodes: 4, num_edges: 4, is_dag: false }`

### 4. Complex Branching Pipeline (`sample-branching-pipeline.json`)
A multi-path pipeline using Filter and Conditional nodes:
```
[Input] ──> [Filter] ──passed──> [LLM] ──> [Merge] ──> [Output]
                    └──failed──> [Text] ──────────────┘
```
- Demonstrates multi-output nodes and convergence
- Backend response: `{ num_nodes: 6, num_edges: 6, is_dag: true }`

---

## Sample Pipeline JSON Format

The `/pipelines/parse` endpoint accepts the following structure:

```json
{
  "nodes": [
    {
      "id": "customInput-1",
      "type": "customInput",
      "position": { "x": 100, "y": 200 },
      "data": { "id": "customInput-1", "nodeType": "customInput" }
    }
  ],
  "edges": [
    {
      "id": "reactflow__edge-customInput-1customInput-1-value-llm-1llm-1-prompt",
      "source": "customInput-1",
      "sourceHandle": "customInput-1-value",
      "target": "llm-1",
      "targetHandle": "llm-1-prompt",
      "type": "smoothstep",
      "animated": true
    }
  ]
}
```

---

## Backend API Response

```json
{
  "num_nodes": 3,
  "num_edges": 2,
  "is_dag": true
}
```

| Field | Type | Description |
|-------|------|-------------|
| `num_nodes` | `int` | Total number of nodes in the pipeline |
| `num_edges` | `int` | Total number of directed connections |
| `is_dag` | `bool` | `true` if the pipeline has no cycles (valid for execution) |
