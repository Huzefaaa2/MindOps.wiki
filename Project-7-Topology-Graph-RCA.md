# Project 7 – Topology Graph RCA Engine

Topology Graph RCA builds a service dependency graph from Kubernetes manifests and trace data,
computes graph analytics, and ranks likely root causes based on error rates + centrality.

## Architecture

```mermaid
flowchart LR
  Manifests[K8s Manifests] --> Nodes[Service Nodes]
  Traces[OTLP Traces] --> Edges[Service Edges]
  Nodes --> Graph[Topology Graph]
  Edges --> Graph
  Graph --> Metrics[Centrality + PageRank]
  Metrics --> RCA[RCA Hints]
```

## What’s implemented

- Manifest and trace ingestion
- Directed dependency graph builder
- Degree centrality + PageRank
- RCA hint scoring (error rate + centrality)
- CLI for JSON report + DOT graph output

## Inputs/Outputs

| Artifact | Format | Description |
| --- | --- | --- |
| Manifests | YAML/JSON | Deployments/StatefulSets/DaemonSets + Services |
| Traces | JSON | OTLP export or flattened span list |
| Report | JSON | Nodes, edges, metrics, RCA hints |
| Graph | DOT | GraphViz DOT for visualization |

## Quickstart

```bash
PYTHONPATH=projects/topology-graph-rca/src python3 -m topology_graph_rca.cli \
  --manifests projects/topology-graph-rca/examples/sample_k8s.yaml \
  --traces projects/topology-graph-rca/examples/sample_trace.json \
  --output out_report.json \
  --output-dot out_graph.dot \
  --output-svg out_graph.svg
```

Note: SVG output requires Graphviz (`dot`) installed.

Render DOT + SVG together:

```bash
PYTHONPATH=projects/topology-graph-rca/src python3 -m topology_graph_rca.cli \
  --manifests projects/topology-graph-rca/examples/sample_k8s.yaml \
  --traces projects/topology-graph-rca/examples/sample_trace.json \
  --render-svg out_graph
```

## Scoring heuristic (MVP)

| Component | Weight |
| --- | --- |
| Error rate | 0.7 |
| PageRank | 0.3 |

## Key files

- `projects/topology-graph-rca/src/topology_graph_rca/analyzer.py`
- `projects/topology-graph-rca/src/topology_graph_rca/ingest.py`
- `projects/topology-graph-rca/src/topology_graph_rca/graph.py`
