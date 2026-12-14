# Aegis Observer — 72-Hour Real Host Trial

This repository contains the time-locked, pre-compiled Aegis standalone daemons, static libraries, and headers required to evaluate Aegis with your AI agent on Linux and macOS.

## Package Contents

| Path | Platform | Description |
| :--- | :--- | :--- |
| `bin/aegis_linux_trial` | Linux (`x86_64`) | Standalone Aegis daemon |
| `bin/aegis_mac_trial` | macOS (Apple Silicon / `arm64`) | Standalone Aegis daemon |
| `lib/libaegis_linux.a` | Linux (`x86_64`) | Pre-compiled static library |
| `lib/libaegis_mac.a` | macOS (Apple Silicon / `arm64`) | Pre-compiled static library |
| `include/aegis.hpp` | All | C++17 integration header |

> **72-Hour Trial Lock:** Both the standalone daemons (`bin/`) and static libraries (`lib/`) enforce an embedded 72-hour evaluation window starting from their build timestamp.

---

## Step 1: Add Aegis to Your AI Agent

Include the lightweight header in your agent's codebase to route telemetry to POSIX shared memory (`/dev/shm` on Linux):

```cpp
#include "include/aegis.hpp"

int main() {
    // 1. Get a secure token for your agent
    uint64_t secure_token = register_agent_to_shared_memory();

    // 2. Push tool-call records directly to the shared memory
    push_to_ring_buffer(secure_token, ...);

    return 0;
}
```

## Step 2: Compile and Link Your Agent

Link your C++17 application directly against the static library matching your operating system.

**Linux (`x86_64`):**
```bash
g++ -std=c++17 your_agent.cpp -I./include lib/libaegis_linux.a -lpthread -lrt -o your_agent
```

**macOS (Apple Silicon / `arm64`):**
```bash
clang++ -std=c++17 your_agent.cpp -I./include lib/libaegis_mac.a -o your_agent
```

## Step 3: Start the Aegis Daemon and Run Your Agent

Open **Terminal 1** and start the standalone Aegis daemon for your OS:

**Linux (`x86_64`):**
```bash
chmod +x bin/aegis_linux_trial
./bin/aegis_linux_trial
```

**macOS (Apple Silicon / `arm64`):**
```bash
chmod +x bin/aegis_mac_trial
./bin/aegis_mac_trial
```
*(If macOS Gatekeeper blocks the unsigned trial binary on first launch, clear the quarantine attribute with `xattr -d com.apple.quarantine bin/aegis_mac_trial` and run it again.)*

Open **Terminal 2** and run your compiled agent:
```bash
./your_agent
```

Aegis will passively observe registered agent telemetry over shared memory without adding network or in-process overhead to your agent.

---

## Evaluation Terms & Commercial Licensing

Aegis is proprietary software developed by **PAGMA Dimensions Private Limited** ([pagmadimensions.com](https://pagmadimensions.com)).

* Pre-compiled binaries and static libraries in this repository are provided strictly for 72-hour technical evaluation.
* For fresh evaluation builds, additional target architectures, or commercial production licensing under NDA, contact **minakshi@pagmadimensions.com**.
