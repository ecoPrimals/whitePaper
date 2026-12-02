# 14 sovereign compute hardware — page 2 of 2

## April 8, 2026: SovereignInit Pipeline — nouveau Replaced

### Full Compute Dispatch Proven (Exp 164)

5/5 E2E phases pass on Titan V via nouveau DRM: f32 write, f32 arithmetic, multi-workgroup (256 threads), f64 write, f64 Lennard-Jones (Newton's 3rd law verified). Pipeline: `WGSL → coral-reef (SM70) → 128B SPH + SASS → NvDevice::dispatch() → DRM EXEC → readback`. 7 bugs found and fixed (NVIF context, subchannel assignment, method offsets, QMD v02_02 bitfields, SPH header, local memory window, sign convention).

### SovereignInit 8-Stage Pipeline (Exp 165)

Every nouveau initialization subsystem replaced with pure Rust. `NvVfioComputeDevice::open_sovereign(bdf)` orchestrates 8 stages from cold/warm to compute-ready:

| Stage | Replaces | Status |
|-------|----------|--------|
| 0 — HBM2 Training | `nouveau_devinit` | ✅ VBIOS interpreter, auto cold/warm |
| 1 — PMC Engine Gating | `mc_init()` | ✅ |
| 2 — Topology Discovery | `gr_init()` topology | ✅ GPC/TPC/SM/FBP/PBDMA |
| 3 — PFB Memory Controller | `fb_init()` | ✅ |
| 4 — Falcon Boot Chain | `secboot + acr` | ✅ 15 strategies |
| 5 — GR Engine Init | `gr_init()` registers | ✅ + FECS method probe |
| 6 — PFIFO Discovery | `fifo_init()` | ✅ |
| 7 — GR Context Setup | `gr_init_ctx()` | ✅ Optional golden save |

### Firmware-as-Ingredient Architecture

GPU falcon firmware (PMU, SEC2, FECS, GPCCS) treated as binary blob ingredients: loaded and sequenced by Rust, executed by GPU hardware. `Hbm2Controller` typestate pipeline with pluggable backends. Ember fork-isolated training RPC. `SovereignInitResult` provides structured `compute_ready()` + `diagnostic_summary()`.

### Updated Layer Status (April 8)

| Layer | Status |
|-------|--------|
| 0-9 | ✅ All proven (PCIe/VFIO/PFB/PFIFO/Channel/PBDMA/MMU/SEC2/WPR/ACR) |
| 10 (HS Auth) | 🔴 VFIO path — bypassed by DRM + SovereignInit |
| 11 (Full Compute) | ✅ PROVEN — f32, f64, multi-workgroup, LJ forces (DRM) |
| 12 (SovereignInit) | ✅ IMPLEMENTED — 8-stage pipeline, `open_sovereign()`, 429 tests |

### Remaining Validation

1. Cold-boot Titan V hardware run of `sovereign_compute_e2e` example
2. Production QCD dispatch (24 shaders) via `open_sovereign()`
3. Cross-vendor: MI50 (AMD) + Titan V (NVIDIA) in same session
4. GSP RPC client for Turing+ cards

---

## Current State (April 12, 2026): Staged Sovereign Init — Ember Sacrificial Architecture

### Zero-MMIO Startup + Per-Stage Fork Isolation

The SovereignInit pipeline now runs through ember's staged fork-isolation architecture. Three changes hardened the system against PCIe bus hangs:

1. **Zero-MMIO startup**: Ember acquires VFIO file descriptors at startup with zero BAR0 I/O. `post_swap_quiesce` removed entirely. All MMIO deferred to explicit RPC calls. Eliminates the "startup lockup" class of failures.

2. **Per-stage fork isolation**: Each SovereignInit stage runs in its own fork-isolated child process with a short timeout (3-15s). If a stage causes a PCIe bus hang, ember kills that child and reports which stage failed. The monolithic 60s timeout is replaced by 9 individually-timed stages.

3. **PRI ring reset stage**: After PMC engine ungating, stale PRI ring faults cause falcon registers to read `0xbad00100`. A new `reset_pri_ring()` stage drains all PRI faults and verifies falcon register accessibility before proceeding to the falcon boot stage.

### Hardware Validation (April 12)

Staged init on Titan V (GV100) after nouveau warm cycle:

| Stage | Timeout | Result | Detail |
|-------|---------|--------|--------|
| probe | 3s | OK | PMC_ENABLE=0x40000020, warm=true |
| hbm2 | 10s | OK | DEVINIT done, HBM2 trained by nouveau |
| pmc | 5s | OK | 5 register writes, engines ungated |
| topology | 5s | OK | 1 GPC, 16 SM, 12 FBP, 4 PBDMA |
| pfb | 5s | OK | Memory controller configured |
| pri_ring_reset | 5s | OK | PRI faults cleared, falcon regs accessible |
| falcons | 15s | TIMEOUT | SEC2 trap (exci=0x041f0000), FBP=0 |

**System stayed alive throughout.** Falcon timeout sacrificed only the child process.

### Remaining Gap: Memory Controller Sleep

After nouveau unbind, the GPU memory controller goes back to sleep (FBP=0 in topology). Falcon firmware upload requires VRAM access via PRAMIN, which fails without an active memory controller. Two paths forward:

1. Capture hot state before nouveau unbinds (FBP=12 while nouveau active)
2. Wake memory controller in PFB stage via VBIOS DEVINIT interpreter

### Architectural Pattern: Ember as Firmware Intermediary

All GPU interaction — including probing, sovereign init, and MMIO — routes through ember. Direct VFIO access from user processes is explicitly warned against in examples. The pattern:

```
caller -> coralctl -> ember RPC -> fork_isolated child -> BAR0 I/O
                                   (sacrificial, short timeout)
```

If the child hangs (PCIe bus hang from uninitialized hardware), ember kills it and remains alive. The caller receives a structured error with the failing stage name. This pattern scales to any GPU generation — the timeout and stage list change, but the safety architecture is constant.

---

## May 2026: Warm Keepalive PROVEN — 183ms Sovereign GPU Init

### Fleet Evolution

K80 (GK210) caught fire during Exp 199 (PMC_ENABLE bulk write + uninitialised
GDDR5 + aged VRM). Replaced by second Titan V, giving identical twin-card
experimentation surface. Current fleet: **2× Titan V (GV100)** + **RTX 5060
(GB206, Blackwell)**. RTX 5060 remains DRM dispatch path; both Titan Vs run
full sovereign VFIO pipeline.

### Hardware Line (Codified)

Cold boot = power-on reset = boot ROM trains HBM2. This is the same wall
NVIDIA's proprietary driver faces. Software cannot train HBM2 — only the
boot ROM, triggered by board-level voltage regulator sequencing, can. This
is an acceptable hardware constraint, not a software limitation.

### Sovereign Boot State Abstraction (Exp 207)

Unified warm/cold boot model: `SovereignBootState` enum (Warm/Cold) with
`ColdBootReason`, `BootCapability` flags, `probe_boot_state()` as single
authoritative detection function. `WarmKeepalive` facade in ember wraps
VfioAnchor + clutch + systemd fd store. `sovereign.profile` RPC returns
µs-precision per-stage timings and register snapshots.

### Reboot-Efficient Sovereign Evolution (Exp 208)

Three stacked optimizations validated end-to-end:

| Optimization | Effect | Files |
|-------------|--------|-------|
| Cold early-exit | 14s → 200ms (cold GPUs skip doomed `memory_training`) | `sovereign_init.rs`, `sovereign_types.rs` |
| Falcon warm preservation | 3.9s → 183ms (skip `pgraph_reset` + `falcon_boot` when FECS running) | `sovereign_init.rs`, `sovereign_strategy.rs` |
| systemd fd store | GPUs stay warm across `systemctl restart` | `dispatch/mod.rs` |

**Result:** 183ms warm pipeline with `compute_ready: true`. 76× faster than
cold. Twin-card validated (183ms ± 5ms on both Titan Vs).

### Falcon Warm Detection

After ACR HS boot, FECS state: CPUCTL=0x10 (HRESET), PC=0xB0+ (firmware
executing). After FLR (VFIO device re-open): CPUCTL=0x10, PC=0x03 (residual).
Detection uses PC threshold >= 0x40 to distinguish genuine firmware from FLR
artifacts. ACR entry points are 0x80+ (code section); FLR residuals are
0x00–0x10 (boot ROM artifacts).

The boot ROM leaves FECS running at PC=0xB0+ after POST. The early falcon
probe detects this on the **first** `sovereign.init` after power cycle —
no ACR boot needed.

### Pipeline Evolution Summary

| Era | Pipeline Time | Dominant Stage | Key |
|-----|-------------|----------------|-----|
| Exp 164 (Apr) | ~14s | memory_training | Full nouveau replacement |
| Exp 207 (May) | 3.9s warm | falcon_boot (94.5%) | Twin-card profiling |
| Exp 208 (May) | **183ms warm** | pri_recovery (46%) | Falcon preservation |

### Updated Layer Status (May 18)

| Layer | Status |
|-------|--------|
| 0-9 | ✅ All proven (PCIe/VFIO/PFB/PFIFO/Channel/PBDMA/MMU/SEC2/WPR/ACR) |
| 10 (HS Auth) | ✅ Bypassed — ACR DMA boot working (Exp 206) |
| 11 (Full Compute) | ✅ PROVEN — f32, f64, multi-workgroup, LJ forces |
| 12 (SovereignInit) | ✅ PROVEN — 183ms warm pipeline, 208 experiments |
| 13 (Warm Keepalive) | ✅ PROVEN — fd store, falcon preservation, daemon restarts |

### Cross-Platform Testing Status

| Architecture | Status |
|-------------|--------|
| **Volta (GV100)** | ✅ Fully validated — 183ms warm, dual Titan V |
| **Blackwell (GB206)** | ✅ DRM dispatch (8/8 roundtrip, SM120) |
| **Kepler (GK210)** | Historical — K80 validated (Exp 190), retired (Exp 199) |
| **AMD Vega 20** | Stub — VegaInit, GRBM/SRBM detection, no falcon equivalent |

### References

- **Experiment write-up**: `hotSpring/experiments/208_REBOOT_EFFICIENT_SOVEREIGN_EVOLUTION.md`
- **gen4 whitepaper**: `gen4/architecture/SOVEREIGN_WARM_KEEPALIVE.md`
- **Upstream handoff**: `infra/wateringHole/handoffs/HOTSPRING_WARM_KEEPALIVE_PROVEN_MAY18_2026.md`
