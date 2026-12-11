# Diagnostic Tools Decision Matrix

## 1. Environment & Privilege Constraints

| Environment | Admin / Root Available | Admin NOT Available |
|---|---|---|
| **Linux (Modern .NET)** | `dotnet-trace` (all providers) or `perfcollect` for kernel stacks | `dotnet-trace` (managed events and CPU sampling only) |
| **Windows (Modern .NET)** | `PerfView` (full ETW kernel + managed traces) | `dotnet-trace` (runs without elevation) |
| **Windows (.NET Framework)** | `PerfView` | No trace fallback; use `procdump -ma` for memory dumps |
| **Containers (Console access)** | `dotnet-trace`, `dotnet-dump`, `dotnet-gcdump` | `dotnet-gcdump` (requires only process ownership) |
| **Kubernetes (No shell access)** | Deploy `dotnet-monitor` sidecar container | Ephemeral debug container (`kubectl debug`) |

---

## 2. Symptom Triage Matrix

### A. High CPU / Spikes
- **Primary Tool**: `dotnet-trace collect -p <PID>`
- **Why**: Captures stack samples to identify hot methods, regex backtracks, or runaway LINQ loops.

### B. High Memory / Out of Memory (OOM)
- **First Pass (Zero downtime)**: `dotnet-gcdump collect -p <PID>`
  - Collects only type names and allocation counts. Pauses the app for only milliseconds.
- **Deep Inspection**: `dotnet-dump collect -p <PID> --type Full`
  - Captures full process memory including string contents and object field values.

### C. Deadlock / Hang / App Freezes
- **Primary Tool**: `dotnet-dump collect -p <PID>`
  - Inspect thread stacks and locked sync blocks (`dotnet-dump analyze dump.dmp` -> `clrstack -all` and `syncblk`).

### D. Slow External HTTP Calls / Networking Timeouts
- **Primary Tool**: `dotnet-trace collect` with networking providers:
  `--providers System.Net.Http,System.Net.Sockets,System.Net.Security`
