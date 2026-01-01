# MindOps Wiki

Welcome to the **MindOps** wiki — a collection of research‑driven observability and autonomous‑operations projects.

## 🧭 MindOps Constellation

```mermaid
flowchart TB
  Core((MindOps))

  P1[CAAT]
  P2[T‑RAG]
  P3[eBPF Bot]
  P4[SLO Copilot]
  P5[Zero‑Touch Telemetry]
  P6[PII Guardrail]
  P7[Topology Graph RCA]

  Core --- P1
  Core --- P2
  Core --- P3
  Core --- P4
  Core --- P5
  Core --- P6
  Core --- P7

  P1 -- cost‑aware policies --> P5
  P2 -- trace context --> P7
  P3 -- coverage signals --> P4
  P4 -- SLO feedback --> P1
  P5 -- telemetry stream --> P2
  P6 -- data hygiene --> P2
  P7 -- RCA insights --> P4
```

## 📁 Projects Overview

| Project | Title | Status |
|---------|-------|--------|
| 1 | [Cost‑Aware Adaptive Telemetry (CAAT)](Project-1-CAAT) | **Implemented** |
| 2 | [Trace‑Native RAG for Root Cause (T‑RAG)](Project-2-T-RAG) | **Implemented** |
| 3 | [eBPF Coverage Bot](Project-3-eBPF-Bot) | **Implemented** |
| 4 | [SLO Copilot + Trace‑Based Testing](Project-4-SLO-Copilot) | Coming Soon |
| 5 | [Zero‑Touch Telemetry for Kubernetes](Project-5-Zero-Touch-Telemetry) | Coming Soon |
| 6 | [PII Guardrail Pre‑Ingest](Project-6-PII-Guardrail) | Coming Soon |
| 7 | [Topology Graph RCA Engine](Project-7-Topology-Graph-RCA) | Coming Soon |

Click on any project name to view detailed documentation.
