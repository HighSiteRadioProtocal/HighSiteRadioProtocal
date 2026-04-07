# HighSiteRadio ⚡

**Bitcoin Infrastructure & Lightning Network Services**

We build production-grade Bitcoin tools — mining proxies, Lightning watchtowers, mempool analytics, and more.

---

## 🛠️ Our Products

| Service | Description | Status |
|---------|-------------|--------|
| [⛏️ Stratum Mining Proxy](https://github.com/HighSiteRadioProtocal/stratum-mining-proxy) | High-performance Stratum V1/V2 mining proxy with auto-failover | 🟢 Live |
| [📡 Nostr Paid Relay](https://github.com/HighSiteRadioProtocal/nostr-paid-relay) | Spam-free Nostr relay with Lightning micropayments | 🟢 Live |
| [🔭 Lightning Watchtower](https://github.com/HighSiteRadioProtocal/lightning-watchtower) | 24/7 channel monitoring with automatic penalty transactions | 🟢 Live |
| [📊 Mempool API Service](https://github.com/HighSiteRadioProtocal/mempool-api-service) | Premium mempool analytics — fee estimation & whale alerts | 🟢 Live |
| [🚀 TX Accelerator](https://github.com/HighSiteRadioProtocal/tx-accelerator) | Unstick low-fee transactions using CPFP via Lightning | 🟢 Live |
| [💎 Ordinals Inscription](https://github.com/HighSiteRadioProtocal/ordinals-inscription-service) | Create Bitcoin NFTs (Ordinals) with optimized fees | 🟢 Live |

---

## 🌐 Live Services

| Service | URL |
|---------|-----|
| Mining Pool Proxy | [pool.highsiteradio.com](https://pool.highsiteradio.com) |
| Nostr Relay | [relay.highsiteradio.com](https://relay.highsiteradio.com) |
| Watchtower | [watchtower.highsiteradio.com](https://watchtower.highsiteradio.com) |
| Mempool API | [mempool.highsiteradio.com](https://mempool.highsiteradio.com) |
| TX Accelerator | [accelerator.highsiteradio.com](https://accelerator.highsiteradio.com) |
| Ordinals | [ordinals.highsiteradio.com](https://ordinals.highsiteradio.com) |

---

## ⚡ Quick Start

All services are available as Docker images:

```bash
# Example: Run the Stratum Mining Proxy
docker pull highsiteradio/stratum-mining-proxy:latest
docker run -d -p 3333:3333 highsiteradio/stratum-mining-proxy:latest
```

---

## 📬 Contact

- 🌐 Website: [highsiteradio.com](https://highsiteradio.com)
- 📧 Support: support@highsiteradio.com

---

<p align="center">
  <img src="https://img.shields.io/badge/Bitcoin-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white" />
  <img src="https://img.shields.io/badge/Lightning_Network-792DE4?style=for-the-badge&logo=lightning&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Nostr-8B5CF6?style=for-the-badge&logo=nostr&logoColor=white" />
</p>
