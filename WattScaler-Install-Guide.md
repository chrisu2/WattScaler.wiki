# WattScaler Install Guide

Zero external Python dependencies (`python3` standard library + native NVIDIA NVML). Works on Windows 10/11 and Linux.

---

## Prerequisites
- **NVIDIA GPU** with drivers installed (`nvidia-smi` works in your terminal)
- **Python 3.10+**
- Any local OpenAI/Anthropic-compatible inference engine (`Ollama`, `vLLM`, `llama-server`, `SGLang`, or `Magnitude`)
- **Admin / `sudo` privileges** (required by NVIDIA drivers to set GPU clock limits via NVML)

---

## Option A: Windows (1-Command Install)
1. Open **PowerShell as Administrator**.
2. Clone and run the installer:
   ```powershell
   git clone https://github.com/chrisu2/WattScaler.git C:\wattscaler
   cd C:\wattscaler
   .\install.ps1
   ```
3. The installer verifies `nvidia-smi`, runs `--calibrate` to find your GPU's Prefill & Decode knees, and registers the **WattScaler** background Scheduled Task.

---

## Option B: Linux (`systemd` Service)
```bash
git clone https://github.com/chrisu2/WattScaler.git /opt/wattscaler
cd /opt/wattscaler
sudo bash install.sh
```
This calibrates your GPU and installs a persistent `systemd` unit (`Restart=always`). Check status anytime:
```bash
sudo systemctl status wattscaler
```

---

## Connect Your AI App (1-Line Change)
Point your client (Open WebUI, LangChain, Cline, ERP/EMR) to WattScaler's local proxy instead of hitting the inference engine directly:

- **WattScaler Proxy URL:** `http://127.0.0.1:11435/v1`
- **Health Check:** `http://127.0.0.1:11435/healthz`
- **Prometheus Metrics:** `http://127.0.0.1:11435/metrics`

### Using a Non-Ollama Backend (`vLLM`, `llama-server`, `Magnitude`)
Pass `--upstream` when starting the proxy:
```bash
# vLLM (port 8000)
python wattscaler_proxy.py --upstream http://127.0.0.1:8000

# llama-server (port 8080)
python wattscaler_proxy.py --upstream http://127.0.0.1:8080

# Magnitude (port 10100)
python wattscaler_proxy.py --upstream http://127.0.0.1:10100
```

---

## Verify on Your Own Hardware (90 Seconds)
Generate a timestamped HTML + JSON audit report comparing Stock vs. Static Lock vs. WattScaler Dual-Knee:
```bash
python wattscaler_proxy.py --phase-bench --report --model llama3.1:8b
```

---

## Troubleshooting & Uninstall
- **`Insufficient Permissions` / `degraded_fail_open` on `/healthz`:** Restart WattScaler from an elevated **Administrator PowerShell** (Windows) or `sudo` / `root` systemd service (Linux). Note: WattScaler fails open and never drops requests even if NVML permissions are missing.
- **Reset GPU clocks manually:** `nvidia-smi -rgc` (WattScaler also resets clocks automatically on clean exit).