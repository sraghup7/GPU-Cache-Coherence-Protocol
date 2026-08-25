# Project 4: GPU Cache Coherence Protocols in gem5

This project implements GPU cache coherence protocols (VIPER) for the gem5 simulator and evaluates them using the MOESI directory-based protocol with Dijkstra benchmark.

## Project Structure

```
Project4-Submission/
├── conf1/                          # Simulation configuration & results
│   ├── config.ini                  # gem5 INI configuration
│   ├── config.json                 # gem5 JSON configuration
│   └── stats.txt                   # Simulation statistics output
├── GPU_VIPER-SQC.sm                # SQC (L1 I-Cache) protocol - SLICC
├── GPU_VIPER-TCC.sm                # TCC (L2 Cache) protocol - SLICC
├── GPU_VIPER-TCP.sm                # TCP (L1 D-Cache) protocol - SLICC
├── MOESI_CMP_directory-L1cache.sm  # MOESI L1 Cache protocol - SLICC
├── project4.patch                  # Patch file with all 3 VIPER protocols
└── README.md                       # This file
```

## Protocols Implemented

### 1. GPU VIPER Protocol Suite (3 machines)
| Machine | Type | Description | States |
|---------|------|-------------|--------|
| **SQC** | L1 I-Cache | Shader Queue Cache - instruction cache | I, V |
| **TCP** | L1 D-Cache | Texture Cache Processor - data cache | I, V, A |
| **TCC** | L2 Cache | Texture Cache - unified L2 | M, W, V, I, IV, WI, A |

**Key Features:**
- Write-through / writeback modes (configurable via `WB` parameter)
- Atomic operation support
- Probe/invalidation handling from directory
- TBE (Transient Buffer Entry) tracking for in-flight requests

### 2. MOESI CMP Directory Protocol
Full MOESI implementation with directory-based coherence:
- **Stable states:** I, S, O, M, M_W, MM, MM_W
- **Transient states:** IM, IS, SM, OM, SI, OI, MI, II
- Separate L1 I-cache (32KB) and D-cache (64KB)
- Directory controller with 256 TBEs

## Simulation Configuration (conf1/)

- **CPUs:** 2× DerivO3CPU (out-of-order, 8-wide issue/commit)
- **Branch Predictor:** TournamentBP with indirect predictor
- **L1 Caches:** 32KB I-cache + 64KB D-cache (2-way, 1-cycle)
- **L2 Cache:** Shared, directory-controlled
- **Memory:** 512MB DDR3-800 (8 ranks × 8 banks, tCL=13.75ns)
- **Network:** Ruby with 3 virtual networks
- **Workload:** Dijkstra shortest path benchmark

## Key Results (from stats.txt)

| Metric | Value |
|--------|-------|
| Simulated Time | 0.03 seconds (30B ticks) |
| Instructions Committed | 11.8M |
| CPI | 0.49 |
| IPC | 2.03 |
| Host Simulation Time | 544 seconds |

## Building & Running

### Prerequisites
- gem5 (tested with gem5-21.x)
- SCons, Python 3, GCC/Clang

### Compile gem5 with protocols
```bash
# Copy protocol files to gem5 source
cp *.sm /path/to/gem5/src/mem/ruby/protocol/

# Build with Ruby + SLICC
scons build/X86/gem5.opt PROTOCOL=GPU_VIPER -j$(nproc)
# Or for MOESI:
scons build/X86/gem5.opt PROTOCOL=MOESI_CMP_directory -j$(nproc)
```

### Run Simulation
```bash
# Using the provided configuration
build/X86/gem5.opt configs/example/ruby_system.py \
    --config-file conf1/config.ini
```

## Files Description

| File | Purpose |
|------|---------|
| `project4.patch` | Unified diff adding all 3 VIPER protocols to gem5 |
| `GPU_VIPER-*.sm` | Individual SLICC protocol files |
| `MOESI_CMP_directory-L1cache.sm` | MOESI L1 protocol (ARM/gem5 standard) |
| `conf1/config.ini` | Full system configuration in INI format |
| `conf1/config.json` | Full system configuration in JSON format |
| `conf1/stats.txt` | Simulation output statistics |

## Academic Context

This is **Project 4** for a Computer Architecture course, focusing on:
- GPU cache coherence protocol design (VIPER)
- SLICC (Specification Language for Implementing Cache Coherence)
- gem5 Ruby memory system modeling
- Performance analysis of coherence protocols

## License

Educational/Research use. Protocol implementations based on AMD GPU VIPER protocol specifications.