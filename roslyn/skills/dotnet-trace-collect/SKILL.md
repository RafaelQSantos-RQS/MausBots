---
name: dotnet-trace-collect
description: ">-"
---

# .NET Production Diagnostics & Trace Collection

Comprehensive guide for selecting, configuring, and executing production diagnostic tools (`dotnet-trace`, `dotnet-dump`, `dotnet-gcdump`, `PerfView`) across Linux, Windows, Docker, and Kubernetes environments.

---

## Agentic RAG — Reference Navigation Matrix

When diagnosing runtime issues or collecting diagnostic artifacts, consult the offline reference manuals in [references/](./references/):

| Area of Concern | Reference Document | Key Topics Covered |
|---|---|---|
| **Tool Selection** | [Diagnostic Tools Decision Matrix](./references/diagnostic-tools-decision-matrix.md) | Symptom-based triage (high CPU, memory growth, hangs, slow requests, 5xx errors), OS and privilege constraints (admin vs non-admin). |
| **CPU & Thread Diagnostics** | [CPU & Thread Tracing Guide](./references/cpu-and-thread-tracing-guide.md) | `dotnet-trace collect`, providers (`Microsoft-Windows-DotNETRuntime`, `System.Net.Http`), thread-time profiling, duration and size limits. |
| **Memory & Crash Dumps** | [Memory & Dump Collection](./references/memory-and-dump-collection.md) | `dotnet-dump collect`, `dotnet-gcdump` (heap-only snapshot), core dump triage, analyzing memory leaks without freezing production. |
| **Containers & Cloud-Native** | [Containers & Kubernetes Diagnostics](./references/containers-and-kubernetes-diagnostics.md) | Capturing traces inside Docker containers, `dotnet-monitor` sidecar pattern, Kubernetes ephemeral debug containers, volume sockets. |

---

## 1. Tool Selection Quick Decision Matrix

| Symptom | Environment | Primary Tool | Collected Artifact |
|---|---|---|---|
| **High CPU or thread pool starvation** | Linux or Windows (Modern .NET) | `dotnet-trace` | `.nettrace` file (Analyze with Speedscope or PerfView) |
| **High CPU with native/kernel code** | Linux (with root) | `perfcollect` | `perf.data.nl` / `.etl` |
| **High CPU on Windows** | Windows (with admin) | `PerfView` | `.etl.zip` |
| **Memory growth / Out of Memory** | Any (Modern .NET, low impact) | `dotnet-gcdump` | `.gcdump` (Heap object types and counts only) |
| **Crash, deadlock, or deep inspection** | Any (Modern .NET, full heap) | `dotnet-dump` | Core dump file (Linux ELF / Windows DMP) |
| **Microservice in Kubernetes** | K8s / Containers without bash | `dotnet-monitor` | On-demand traces/dumps via HTTP API |

---

## 2. Essential CLI Commands

```bash
# 1. Discover the process ID (PID) of the .NET application:
dotnet-trace ps

# 2. Collect a 60-second CPU trace:
dotnet-trace collect -p <PID> --duration 00:01:00 -o production-trace.nettrace

# 3. Collect a lightweight GC heap snapshot (< 1 second pause):
dotnet-gcdump collect -p <PID> -o memory-leak.gcdump

# 4. Collect a full memory dump:
dotnet-dump collect -p <PID> --type Full -o crash-dump.dmp
```
