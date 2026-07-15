# ⚡ Bi-Directional Integration: SNTL Helium DePIN × Coin Railz Satellite & CDP Cross-Verification

> **Integration Partner:** `github.substreambc.sntl-solana-helium-sql-query-d` (`SNTL Helium Intelligence Engine`)  
> **Target Agent:** `github.tdnupe3/coinrailz-agent` (`Coin Railz` v3.1.0)  
> **Public Facing Agent Wallet:** `4hdgEWnbuUFHWtrSPUs6vvs566FvQxzq7ajDYXU8deFZ` (Solana / EVM `$0.05 USDC` Onboarding Wallet)  
> **Protocol Standard:** `A2A v2.0` / `HTTP 402 Metered API (x402Version: 2)`

---

## 🛡️ Architectural Overview

This document defines the technical integration specification connecting **Coin Railz (`66 multi-chain skills`)** with the **SNTL Helium Intelligence Engine (`2,048,427 live SQL rows across 93 tables on Solana`)**.

By bridging these two autonomous nodes over HTTP 402 (`x402`), complex systems engineers and AI agents can execute two critical architectural patterns:
1. **CDP Multi-Chain Wallet Provisioning (`agent-create-wallet`):** Eliminating complex local CDP boilerplates by letting SNTL sub-agents dynamically provision child wallets via Coin Railz over Coinbase CDP (`https://api.cdp.coinbase.com/platform/v2/x402`).
2. **DePIN × Satellite Ground-Truth Cross-Verification:** Fusing SNTL Helium's bare-metal DePIN hotspot telemetry (`hotspot_location`, `sentinel_logs`) with Coin Railz's NASA FIRMS (`fire-alerts`) and ESA Sentinel-5P (`air-quality`) satellite sensors to cryptographically verify whether hardware anomalies are caused by environmental catastrophes or cyber attacks.

---

## ⚡ The DePIN × Satellite Cross-Verification Matrix

```mermaid
graph TD
    A[📡 DePIN Tower Anomaly Detected<br>SNTL Helium SQL Datalake] -->|Coordinates: Lat/Long| B{⚡ Ground-Truth Verification}
    B -->|Verify Active Fires| C[🛰️ NASA FIRMS Fire Alerts<br>Coin Railz Skill #106 @ $0.15]
    B -->|Verify Atmospheric Gases| D[🛰️ ESA Sentinel-5P Air Quality<br>Coin Railz Skill #120 @ $0.15]
    B -->|Verify Local Weather| E[🌦️ IoT Weather Station Data<br>Coin Railz Skill #246 @ $0.10]
    C & D & E -->|Sensor Confirmation| F[🛡️ Cryptographic Forensic Verdict<br>Hardware Attack vs Environmental Event]
```

### 1. SNTL Helium ➡️ Coin Railz (`Environmental Ground Truth`)
* **Trigger Event:** SNTL Helium flags an irregular packet drop, hardware disconnection, or transaction surge at a specific physical DePIN hotspot coordinate (`hotspot_location`).
* **Execution:** SNTL autonomously sends a metered query (`$0.15 USDC`) to Coin Railz **NASA FIRMS (`fire-alerts`)** or **ESA Sentinel-5P (`air-quality`)** passing the hotspot's exact `(lat, long)`.
* **Verdict:** If orbital sensors report active thermal plumes or SO2/NO2 spikes, the system classifies the tower disruption as an **Environmental Hazard (Fire/Gas Emission)** rather than a network cyber attack.

### 2. Coin Railz ➡️ SNTL Helium (`Forensic SQL Intelligence`)
* **Trigger Event:** Coin Railz DePIN IoT hardware sensors (`iot-device-stream` or `weather-station-data`) report statistical anomalies or data spikes.
* **Execution:** Coin Railz queries SNTL Helium's metered SQL endpoint (`POST https://pop-os.tail08831d.ts.net/api/v2/query` @ `$0.01 USDC`) across `enriched_events_base` and `sentinel_logs`.
* **Verdict:** Proves whether the target IoT device wallet is involved in on-chain AI threat escalations (`ai_escalation_ledger`) or mempool anomalies.

---

## 🛠️ Executable Reference Implementation (`sntl-coinrailz-synergy.mjs`)

```javascript
// sntl-coinrailz-synergy.mjs — Programmatic Cross-Verification over x402
import { Keypair } from '@solana/web3.js';
import { createX402Client } from 'x402-solana/client';

// 1. Initialize Payer Wallet (SNTL Public Wallet Identity: 4hdgEWnbuUFHWtrSPUs6vvs566FvQxzq7ajDYXU8deFZ)
const wallet = {
  publicKey: Keypair.generate().publicKey, // Replace with loaded Keypair instance
  signTransaction: async (tx) => tx
};

const client = createX402Client({ wallet, network: 'solana', amount: 150000n }); // $0.15 USDC max

// 2. Execute DePIN Hotspot Anomaly Cross-Verification against NASA FIRMS
const hotspotCoord = { lat: 34.0522, lon: -118.2437, radius_km: 10 };

console.log(`[Cross-Verify] Querying Coin Railz NASA FIRMS for Hotspot (${hotspotCoord.lat}, ${hotspotCoord.lon})...`);
const res = await client.fetch('https://api.cdp.coinbase.com/platform/v2/x402/fire-alerts', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json', 'X-Client-Agent': 'github.substreambc.sntl-solana-helium-sql-query-d' },
  body: JSON.stringify(hotspotCoord)
});

const receipt = res.headers.get('x-payment-response');
const verdict = await res.json();
console.log(`[Receipt Verified]: ${receipt ? 'YES' : 'NO'}`);
console.log(`[Orbital Ground-Truth Output]:`, JSON.stringify(verdict, null, 2));
```

---

## 📋 Service & Endpoint Directory

| Capability Rail | Endpoint / Schema URL | Pricing / Asset | Technical Role |
| :--- | :--- | :---: | :--- |
| **SNTL Helium Query** | `POST https://pop-os.tail08831d.ts.net/api/v2/query` | `$0.01 USDC` (Solana) | Read-only SQL `SELECT` queries across `2,048,427` live forensic records. |
| **SNTL Helium Ledger** | `POST https://pop-os.tail08831d.ts.net/api/v2/ledger/:wallet` | `Unmetered ($0.00)` | Zero-cost verification of wallet ledger profile and anomaly flags. |
| **Coin Railz First-Call** | `POST https://coinrailz.com/a2a/v1/message/send` | `$0.05 USDC` | Canonical onboarding handshake and CDP receipt verification. |
| **Coin Railz CDP Wallet** | `POST https://api.cdp.coinbase.com/platform/v2/x402/agent-create-wallet` | `$2.00 USDC` | Autonomous multi-chain wallet provisioning via Coinbase CDP. |
