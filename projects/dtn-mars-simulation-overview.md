# 🚀 Delay-Tolerant Networking (DTN) & Store-and-Forward Simulation

## 📌 The Problem
Standard terrestrial internet protocols (**TCP/IP**) rely on continuous end-to-end connectivity and quick round-trip acknowledgments (ACKs). In deep-space communication—such as between **Earth and Mars**—one-way signal latency ranges from **3 to 22 minutes**, alongside frequent line-of-sight disruptions. Under these conditions, traditional TCP connections repeatedly time out and fail.

## 💡 The Objective
Designing and simulating an **Offline-First, Store-and-Forward** communication architecture inspired by Delay-Tolerant Networking (DTN) principles:
- **Zero Data Loss:** Automatically buffer and persist outgoing data packets locally during link outages.
- **Link State Detection:** Continuously monitor connection availability between nodes.
- **Auto-Synchronization:** Automatically forward and synchronize queued bundles once signal connectivity is restored.

## 🛠️ Planned Lab Environment
- **OS:** Ubuntu Linux & Debian VMs (VMware Workstation)
- **Focus Areas:** Network latency simulation, socket programming, local queuing, and packet integrity verification.

> *Note: Core simulation scripts and architecture blueprints are currently maintained in a private development repository while prototyping is in progress.*
