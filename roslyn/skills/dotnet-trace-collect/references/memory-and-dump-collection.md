# Memory Leaks & Dump Collection Guide

## 1. `dotnet-gcdump` (Lightweight Heap Snapshots)

A `.gcdump` file captures only the graph of GC heap objects (type names, sizes, references). It does **not** capture memory contents (strings, passwords, fields).

### Advantages:
- File size is very small (typically 10-50 MB even for 4 GB processes).
- Pauses the application for only milliseconds.
- Safe to run on live production traffic.

### Command:
```bash
dotnet-gcdump collect -p <PID> -o memory-leak.gcdump
```

Open the `.gcdump` file directly in Visual Studio or PerfView to compare two snapshots over time (diff) and see which classes are multiplying.

---

## 2. `dotnet-dump` (Full Process Dumps)

Captures full process memory.

```bash
# Collect full dump:
dotnet-dump collect -p <PID> --type Full -o full-process.dmp
```

### Built-in Analysis CLI:
You can analyze dumps on Linux without Windows or Visual Studio:

```bash
dotnet-dump analyze full-process.dmp
```

Inside the interactive analyzer shell:
```
# Display summary of all objects on the GC heap:
> dumpheap -stat

# Inspect instances of a specific large class (by MethodTable):
> dumpheap -mt 00007ff8a1b2c3d0

# Trace why an object is still alive (GC roots):
> gcroot 000001a4f02938a0

# Display call stacks of all threads:
> clrstack -all

# Check for deadlocked synchronization locks:
> syncblk
```
