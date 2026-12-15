# Aegis Real-Host Observer — 72-Hour Evaluation SDK

Aegis is a bare-metal C++17 telemetry and anomaly-detection firewall engineered for autonomous AI agent swarms.

Unlike the synthetic stress-test harness (`Aegis_trial_observer`), this repository provides the **Real-Host Evaluation SDK** (`include/aegis.hpp` and time-locked static libraries) so you can link Aegis directly into **your own live C++17 host application** and evaluate real-time anomaly detection against your actual agent workloads.

---

## Package Contents

| Path | Platform | Description |
| :--- | :--- | :--- |
| `include/aegis.hpp` | All | C++17 public integration header |
| `lib/libaegis_linux.a` | Linux (`x86_64`) | 72-hour time-locked static library |
| `lib/libaegis_mac.a` | macOS (`arm64` / Apple Silicon) | 72-hour time-locked static library |

---

## Quick Integration (3 Lines in Your Host)

Include `aegis.hpp`, instantiate `Aegis` once in your host process, register each agent, and call `log()` at each tool-call or execution boundary:

```cpp
#include "aegis.hpp"
#include <iostream>

int main() {
    // 1. Start the Aegis engine (starts lock-free ring buffer & background observer threads)
    Aegis engine;

    // 2. Register an autonomous agent to receive a secure session token
    uint64_t agent_token = engine.register_agent();

    // 3. Log execution telemetry at each step (O(1) non-blocking ingestion)
    // log(secure_token, action_hash, prompt_tokens, action_status, app_latency_ms, payload_tokens)
    uint16_t anomaly_flag = engine.log(
        agent_token,
        0x1A2B3C4DULL, // Hash of tool/action invoked
        512,           // Prompt token count
        1,             // Action status (1 = success, 0 = failure)
        18,            // Application latency in ms
        256            // Payload token count
    );

    if (anomaly_flag != 0) {
        std::cout << "[Aegis] Anomaly detected. Bitmask: " << anomaly_flag << std::endl;
    }

    // 4. Graceful exit via C++ RAII: ~Aegis() flushes aegis_session_report.txt & aegis_ledger.bin
    return 0;
}
