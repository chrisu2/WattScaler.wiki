# WattScaler Wiki

**WattScaler** is a zero-dependency, fail-open GPU power and clock controller for on-premise and datacenter AI inference. It sits transparently in front of local LLM runtimes and switches GPU clocks in ~1.6 ms via native NVML between calibrated **Prefill** and **Decode** silicon knees.

---

## 1. How Dual-Knee Switching Works
- **Why `nvidia-smi -pl` isn't enough:** Modern NVIDIA GPUs enforce high firmware power floors (175 W on RTX 5070, 400 W on RTX 5090) and still allow millisecond transient amperage spikes that trip PSUs and heat 12V-2x6 power connectors.
- **Why static underclocking fails in production:** Locking clocks to a single low frequency slows compute-bound long-prompt prefill by 55%+.
- **WattScaler's 3-State Dual-Knee Proxy (`:11435`):**
  1. **Prefill Knee (e.g., `2250 MHz`):** Handles compute-bound prompt ingestion fast while cutting peak boost voltage waste.
  2. **Decode Knee (e.g., `1500 MHz`):** Snaps SM clocks down on the first streamed token while keeping VRAM bandwidth at 100%.
  3. **Prompt-Length Gating:** Short prompts (`< 1,200` chars) stay in Decode Knee so they never disrupt concurrent decode users.

---

## 2. Supported Inference Backends
WattScaler is backend-agnostic—point `--upstream` at any OpenAI- or Anthropic-compatible streaming server:
- **Ollama:** `http://127.0.0.1:11434` *(default)*
- **vLLM:** `http://127.0.0.1:8000`
- **llama.cpp (`llama-server`):** `http://127.0.0.1:8080`
- **SGLang:** `http://127.0.0.1:30000`
- **Magnitude (Apache 2.0):** `http://127.0.0.1:10100`

---

## 3. Quick Start & 60-Second Verification
```bash
git clone https://github.com/chrisu2/WattScaler.git
cd WattScaler

# 1. Auto-calibrate Prefill & Decode knees for your GPU
python wattscaler_proxy.py --calibrate --model llama3.1:8b

# 2. Generate a timestamped HTML/JSON audit report on your own silicon
python wattscaler_proxy.py --phase-bench --report --model llama3.1:8b
```

**Production Installation (Background Service):**
- **Windows (Admin PowerShell):** `.\install.ps1`
- **Linux (`systemd`):** `sudo bash install.sh`

---

## 4. Enterprise Readiness & Safety Guarantees
- **Fail-Open Proxy:** If NVML ever loses permissions or errors out, WattScaler never drops an inference request—it logs once, unlocks clocks cleanly, and reports `degraded_fail_open` on `GET /healthz`.
- **Thermal Watchdog:** Continuously monitors GPU thermals and steps down clocks automatically if a closet or rack exceeds `78 °C`.
- **Observability:** Native Prometheus metrics at `GET /metrics` and health checks at `GET /healthz`.
- **Zero-PII Guarantee:** WattScaler never reads, logs, or transmits prompts, documents, or customer data.

---

## 5. Community Benchmarks & Commercial Support
- **Share your GPU numbers:** Post your `--phase-bench` results in [GitHub Discussions](https://github.com/chrisu2/WattScaler/discussions).
- **Turnkey On-Premise AI & Founding Partners (v2.0+):** Visit [wattscaler.com](https://wattscaler.com) or email `partners@wattscaler.com`.