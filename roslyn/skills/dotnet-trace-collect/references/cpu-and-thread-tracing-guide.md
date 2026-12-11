# CPU & Thread Tracing Guide

## 1. Installing Diagnostic Tools

Diagnostic tools are installed as .NET global tools:

```bash
dotnet tool install -g dotnet-trace
dotnet tool install -g dotnet-dump
dotnet tool install -g dotnet-gcdump
```

---

## 2. Capturing CPU Traces with `dotnet-trace`

### A. Standard CPU Sampling Trace (Default)
Captures managed call stacks sampled every 1 millisecond:

```bash
# Discover PID:
dotnet-trace ps

# Collect a 30-second trace:
dotnet-trace collect -p <PID> --duration 00:00:30 -o cpu-trace.nettrace
```

### B. Thread-Time Trace (Diagnosing Sync-Over-Async & Blocking)
Standard CPU traces only show what threads do when burning CPU. When threads are blocked waiting on locks, database calls, or thread pool starvation, use `thread-time` profile:

```bash
dotnet-trace collect -p <PID> --profile cpu-sampling --providers Microsoft-Windows-DotNETRuntime:0x4C14FCCBD:5
```

### C. Limiting Buffer Size for Long-Running Reproductions
To prevent filling the disk during long-running investigations, use a circular buffer:

```bash
# Sets a 256 MB circular buffer; continuously overwrites oldest events
dotnet-trace collect -p <PID> --buffersize 256 -o circular-trace.nettrace
```

---

## 3. Analyzing the `.nettrace` Artifact

- **Speedscope (Web / Cross-Platform)**: Open [https://www.speedscope.app](https://www.speedscope.app) in any browser and drop the `.nettrace` file. Provides Flamegraphs and Call Trees.
- **PerfView (Windows)**: File -> Open -> Select `.nettrace` -> Double click `CPU Stacks`.
- **Visual Studio**: Drag and drop `.nettrace` directly into Visual Studio to view the CPU Usage profiler.
