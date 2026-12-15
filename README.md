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
```

---

## Compile & Link With Your Host

**Linux (`x86_64`):**

```bash
g++ -std=c++17 -O3 your_host.cpp -I./include lib/libaegis_linux.a -lpthread -lrt -o your_host_app
```

**macOS (`arm64` / Apple Silicon):**

```bash
clang++ -std=c++17 -O3 your_host.cpp -I./include lib/libaegis_mac.a -o your_host_app
```

---

## Forensic Output & Shutdown

When your host process exits cleanly, the `Aegis` destructor (`~Aegis()`) automatically halts ingestion, joins background observer threads, and flushes all buffered telemetry into your working directory:

* `aegis_session_report.txt` — Human-readable forensic audit log with millisecond timestamps and anomaly bitmasks.
* `aegis_ledger.bin` — Raw binary telemetry ledger.

---

## Diagnostic Legend (Anomaly Flags)

Each call to `engine.log(...)` and each line in `aegis_session_report.txt` returns a bitmask flag identifying the exact invariant triggered:

| Bitmask | Flag | Description |
| :--- | :--- | :--- |
| `0` | `STATUS_HEALTHY` | Normal operation |
| `1` | `LOOP_UNRESOLVED_TRAP` | Agent repeating exact actions or permuted arguments |
| `2` | `COGNITIVE_STALL` | Agent stuck in text-generation / apology spiral |
| `4` | `VELOCITY_SPIKE` | Actions occurring faster than physical I/O limits |
| `8` | `APP_IDLE_STALL` | Dead air, timeouts, or API 429 rate limits |
| `16` | `CONTEXT_HEMORRHAGE` | Sudden massive spike or drop in prompt tokens |
| `32` | `ACTION_THRASHING` | Agent bouncing between two states (A-B-A) |
| `64` | `ZOMBIE_STREAK` | Consecutive standard application errors |
| `128` | `PHANTOM_STRIKEOUT` | Hallucinated tools or out-of-order execution |
| `256` | `SLOW_BOIL_CREEP` | Derivative token waste over time |
| `512` | `READ_ONLY_SPIRAL` | Endless reading/researching without action |
| `1024` | `SWARM_DEADLOCK` | Multi-agent infinite ping-pong loop |
| `2048` | `PAYLOAD_FLOOD` | Sudden massive data ingestion/output spike |

---

## Evaluation Terms & Commercial Licensing

* **72-Hour Time Lock:** The static libraries in `lib/` contain the full industrial feature set but permanently halt execution **72 hours** after their compilation timestamp.
* **Extended Evaluations:** Up to three (3) free 72-hour evaluation builds are available for technical verification. Subsequent 72-hour evaluation builds (4th evaluation onward) are invoiced at **$2,000 USD** per build.
* **Industrial Production License:** Non-time-locked industrial binaries and out-of-process POSIX shared-memory daemon deployments are delivered under formal commercial NDA and licensing agreement.

**Contact:**
* **Email:** minakshi@pagmadimensions.com
* **Web:** pagmadimensions.com

---

## License

**Proprietary and Confidential | Copyright (c) 2026 PAGMA Dimensions Private Limited. All Rights Reserved.**

This repository and its contents are strictly proprietary. Unauthorized copying, modification, distribution, reverse engineering, or production execution of this software, via any medium, is strictly prohibited without an explicit commercial license agreement.
