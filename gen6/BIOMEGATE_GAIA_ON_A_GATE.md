# biomeGate · Gaia on a Gate · USB Seed Amalgam

**Generation:** gen6 (mouth + body)  
**Kind:** theory  
**Plan:** `wateringHole/handoffs/BIOMEGATE_USB_AMALGAM_PLAN_2026-12-05.md`  
**Stamp:** 2026-12-05

---

## 1. What it feels like

Yes: **biomeGate becomes Gaia on a gate** — a standalone self-datacenter that boots water from a USB seed, not a cloud lease.

| SteamOS feeling | Gaia / biomeOS feeling |
|-----------------|------------------------|
| Linux underneath | Linux kernel + **GRUB** you still own |
| Big Picture = games | **NUCLEUS** = primals · Neural API · tissue mouths |
| Proton translates games | **Neural API** translates capabilities (320+) |
| Game library | **plasmidBin** / LiveSpore genomes |
| Immutable root + home | Sovereign root · mutable `/home` · ZFS/data pool |
| Deck as appliance | **biomeGate as appliance** — Threadripper · 3090 · +second GPU · 128→256 GB |

It does **not** feel like “biomeOS replaces the kernel.”  
It feels like **SteamOS did for gaming**: a focused experience on Linux — here the focus is **sovereign compute + local AI + mesh**, with GRUB/inetc still reachable.

---

## 2. The amalgam (precise)

```
┌─────────────────────────────────────────────────────────┐
│  GRUB  (you can always pick a kernel / recovery)         │
├─────────────────────────────────────────────────────────┤
│  Linux kernel  (+ optional SteamOS/Holo-class userspace) │
├─────────────────────────────────────────────────────────┤
│  biomeOS NUCLEUS  (orchestrator · Neural API · IPC)      │
│    Tower (BearDog+Songbird) · Node (ToadStool+GPU)       │
│    Nest (NestGate) · Squirrel (AI) · water fleet mouth   │
├─────────────────────────────────────────────────────────┤
│  Gaia gate identity  (mito beacon · dated tissues · HUD) │
└─────────────────────────────────────────────────────────┘
```

**lithoSpore / LiveSpore** = the **USB seed** (bootable Alpine+genomes *or* install media that lays this stack onto disk).  
**Rufus** = how Windows flashes that seed onto the stick.  
**First true full deployment** = that stick → bare metal biomeGate → self-datacenter that drinks and serves water without polaris babysitting.

---

## 3. Hardware destiny (this box)

- Threadripper seat · **RTX 3090** now · wire **another GPU** when ready  
- **128 GB** seated today · path to **256 GB** after network/OS stable  
- Role: Node Atomic + GPU crankshaft + local tissue bank + fleet peer on `:11434` → water `:11435`

---

## 4. Spore types (already in biomeOS doctrine)

| Spore | Boot? | Job |
|-------|-------|-----|
| **LiveSpore** | Yes (Alpine + genomes) | Bare metal / rescue / first install |
| **ColdSpore** | No (data only) | Update genomes on a living OS |

gen6 amalgam prefer **LiveSpore → disk install** for biomeGate root, keeping GRUB.

---

## 5. Relation to mouths

Once live, biomeGate is not a client of Cursor — it is a **gate mouth**:

- house Ollama on the 3090(+companion)  
- joins water fleet  
- Neural API routes squirrel ↔ primals on-box  
- polaris/eastgate become peers, not landlords  

---

## 6. Honesty before Rufus

Theory is ready. **Flash is not.** Pre-flight (planning doc) must prove: LiveSpore binaries, bootable ISO/image build, docker/bench reagents where relevant, biomegate console or intentional wipe of the stuck Ubuntu GDM seat.
