# Overclock Mesh (OVL) 🌌

Overclock Mesh is a decentralized, physical infrastructure coordination prototype built natively on Hacash. The project establishes an on-chain identity and scheduling framework for fractional GPU/CPU cluster leasing. By leveraging the physical proof-of-work (PoW) security of HACD, the platform introduces a sybil-resistant mechanism to register, verify, and prioritize bare-metal computing resources without centralized oversight.

> ⚠️ **PROTOTYPE STATUS DISCLOSURE:** Overclock Mesh is currently an early-stage architectural tokenomics and UI design prototype. Initial asset formation establishes cryptographic identity credentials ($GRID$) and network accounting units ($OVL$). It does not connect to live distributed bare-metal clusters or automated virtual machine container networks on Day 1. Full compute scheduling and runtime integration are subject to future engineering development phases.

---

## 📊 Dual-Asset Architecture

Using the **Immutable Formation Model**, users lock native assets to spawn a dual-asset network layer package. Each formed infrastructure lot requires:
* **Asset Lock:** `1 HACD` + `0.1 HAC` (Burn/Layer Lock)
* **Wallet Limit:** Strict ceiling of `10 Lots` maximum per wallet boundary to prevent corporate whale centralization.

### 1. Non-Fungible Token: $GRID Profiles
* **Yield:** Exactly `1 GRID` per lot (Max supply: 500).
* **Function:** Operates as an immutable, machine-readable cryptographic hardware passport. In future phases, this token functions as the required access credential to register an active bare-metal machine into the scheduling queue.

### 2. Fungible Token: $OVL Credits
* **Yield:** `15,000 OVL` per lot (Max supply: 7,500,000 OVL).
* **Function:** Planned for future utility as fractional computational allocation credits, programmatic compute-time leasing, and priority task scheduling within the network.

---

## 🛠️ Repository Directory Map

```text
├── README.md                 # System overview and architecture spec
├── index.html                # Interactive frontend formation simulator
├── launch_spec.json         # Machine-readable tokenomics parameters
└── documentation/
    ├── stack_design.md       # Economic logic and asset layers
    └── compliance_audit.md   # Roast-mode infrastructure disclosures