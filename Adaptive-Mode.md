# Adaptive Mode

> [!NOTE]
> **Adaptive Mode is Linux only (not supported on macOS).** On macOS, the Adaptive tab and associated configuration options are disabled because real-time SMU telemetry loops require direct Linux kernel sysfs and `/dev/cpu/*/msr` interfaces. All static preset and automation features remain cross-platform.

Adaptive Mode is a real-time, closed-loop power and frequency scaling engine. Instead of enforcing static wattage and frequency boundaries, Adaptive Mode continuously reads processor temperature, core utilization, memory frequency, and GPU load, calculating dynamic power targets multiple times per second. The algorithm increases compute throughput during heavy workloads while constraining package power when approaching thermal limits.

For static power profiles, refer to [[Custom Presets]]. For event-driven profile switching based on AC power status, refer to [[Automations]]. For daemon configuration keys, refer to [[Configuration]].

---

## Editor Interface and Preset Controls

Open tab `3` in the ZenTune TUI or click **Adaptive**.

The interface requires platform detection as `Amd_Apu` or `Amd_Desktop_Cpu`. Auxiliary sections (iGPU overdrive, ASUS platform profiles, NVIDIA discrete GPU controls) activate only when supporting hardware components are detected.

### Header Controls
- **Saved Presets**: Dropdown selector of configured adaptive profiles.
- **New preset name**: Text entry field designating the profile label.
- **Save**: Writes parameters to `adaptive.json`. If the modified profile is currently active, values update live without restarting the background thread.
- **Duplicate**: Clones the current configuration under an auto-incremented name.
- **Delete**: Removes the selected preset from disk. Deleting an active profile halts Adaptive Mode.
- **Start / Stop**: Toggles the background execution thread within the daemon.

---

## Parameter Reference and Default Values

Adaptive Mode configuration options are organized into four functional groups:

### Primary Adaptive Settings

| Parameter | Key | Default | Raw Range | TUI Slider Limit | Function |
|---|---|---|---|---|---|
| **Polling Rate** | `interval` | `2.0` s | `1` – `8` s | `1` – `8` s | Frequency of telemetry evaluation and SMU dispatch cycles. |
| **Max Temperature Limit** | `max_temp` | `95` °C | `10` – `105` °C | `10` – `105` °C | Hard thermal ceiling (default 95°C). Package power decrements as temperatures approach this limit. |
| **Max Power Limit** | `power` | `28` W | `5` – `300` W | `8` – `300` W | Upper power boundary allowed during sustained load. |
| **Curve Optimiser** | `enable_co` | `off` | boolean | boolean | Toggles real-time Curve Optimizer voltage curve scaling. |
| **Max Curve Optimiser Limit** | `co_max` | `30` | `0` – `55` | `0` – `50` | Maximum negative all-core Curve Optimizer offset applied under load. |

### Turbo Boost Overdrive iGPU Settings

These settings control dynamic graphics frequency scaling on APU architectures with integrated graphics:

| Parameter | Key | Default | Raw Range | TUI Slider Limit | Function |
|---|---|---|---|---|---|
| **Turbo Boost Overdrive iGPU** | `enable_igpu` | `off` | boolean | boolean | Enables dynamic iGPU clock adjustments based on execution load. |
| **Maximum iGPU Clock Limit** | `igpu_max` | `1900` MHz | `400` – `3400` MHz | `200` – `3400` MHz | Upper clock bound for integrated graphics cores (default 1900 MHz). |
| **Minimum iGPU Clock Limit** | `igpu_min` | `400` MHz | `200` – `3400` MHz | `200` – `3400` MHz | Base clock floor preventing graphics under-frequency stutter. |
| **Minimum CPU Clock Limit** | `min_cpu_clk` | `1500` MHz | `400` – `4200` MHz | `1000` – `4000` MHz | Core frequency floor below which iGPU clocks throttle to prioritize CPU compute (default 1500 MHz). |

### ASUS Platform Profile

Visible exclusively on ASUS mobile hardware supporting `asus-wmi`:

| Parameter | Key | Default | Choices | Function |
|---|---|---|---|---|
| **ASUS Power Profile** | `enable_asus` | `off` | boolean | Locks the selected ASUS thermal profile during execution. |
| **ASUS Performance Mode** | `asus_mode` | `1` (Balanced) | `0`: Silent, `1`: Balanced, `2`: Turbo | Thermal policy enforced via `throttle_thermal_policy`. |

### NVIDIA Discrete GPU Tuning

Visible exclusively when an NVIDIA discrete GPU is detected via NVML:

| Parameter | Key | Default | Raw Range | TUI Slider Limit | Function |
|---|---|---|---|---|---|
| **NVIDIA GPU Tuning** | `enable_nvidia` | `off` | boolean | boolean | Enforces static GPU clock offsets and power caps during execution. |
| **Max GPU Clock** | `nv_max_clk` | `4000` MHz | `400` – `4000` MHz | `400` – `4000` MHz | Frequency lock ceiling (`=4000` resets lock; `<4000` locks frequency). |
| **GPU Core Offset** | `nv_core_offset` | `0` MHz | `-1000` – `4000` MHz | `-500` – `2000` MHz | Direct core clock offset applied via NVML. |
| **GPU Mem Offset** | `nv_mem_offset` | `0` MHz | `-1000` – `4000` MHz | `-500` – `2000` MHz | Direct VRAM clock offset applied via NVML. |
| **GPU Power Limit** | `nv_power_limit` | `0` W | `0` – `700` W | *(Manual/config)* | Discrete GPU power envelope. `0` maintains factory default. |

> [!NOTE]
> **TUI Slider Limits vs Raw Custom Preset Limits**: While raw preset JSON configurations and SMU registers accept wider limits (e.g. power limits down to 5 W, Curve Optimizer offsets up to -55, CPU clock floors between 400 and 4200 MHz, and NVIDIA offsets between -1000 and +4000 MHz), the Textual TUI (`adaptiveView.py`) constrains interactive sliders to conservative bounds (power: 8–300 W, co_max: 0–50, min_cpu_clk: 1000–4000 MHz, nv_core_offset / nv_mem_offset: -500 to +2000 MHz) to prevent system instability from extreme manual inputs.

---

## Dynamic State Machine and Control Algorithms

The Adaptive Mode loop operates inside `daemon/adaptive.py` and `engine/adaptive.py`. Each polling tick gathers system metrics (`cpu_temp`, `cpu_load`, `igpu_load`, `igpu_clk`, `mem_clk`, `cpu_clk`) and applies four coordinated control stages.

```
                      ┌───────────────────────────┐
                      │    Telemetry Sampling     │
                      │ Temp, Load, Clocks, Power │
                      └─────────────┬─────────────┘
                                    │
         ┌──────────────────────────┼──────────────────────────┐
         ▼                          ▼                          ▼
┌──────────────────┐       ┌──────────────────┐       ┌──────────────────┐
│Power Limit Ramp  │       │Curve Optimizer   │       │iGPU Overdrive    │
│2-Tick Warmup     │       │Load < 5%: 0      │       │Mem >= 550 MHz    │
│8W Floor          │       │Load > 80%: co_max│       │CPU > min_cpu_clk │
│1W Deadband       │       │Clamp: max 55     │       │15 MHz Deadband   │
└──────────────────┘       └──────────────────┘       └──────────────────┘
```

### 1. Power Limit Ramp (`update_power_limit`)
- **Initial Warm-up Phase (`state.tick < 2`)**:  
  During the first two polling cycles, the engine runs three incremental test steps setting the power floor to `preset.power - 5 W`. This stabilizes voltage rails and allows initial thermal capacitance to settle without aggressive overshoot.
- **Standard Phase Floor**:  
  After the warm-up cycles complete, the engine enforces a hard operational floor of **8 W**. The power target cannot decrement below this boundary regardless of thermal readings.
- **Thermal Decrement**:  
  When observed temperature reaches within 2°C of the ceiling (`temp >= max_temp - 2`), power limits reduce by **2 W** per evaluation cycle.
- **Load-Based Headroom Increment**:  
  When processor load exceeds 10% (`load > 10`) and core temperatures maintain at least 5°C of headroom (`temp <= max_temp - 5`), power limits increase by **2 W** up to `preset.power`.
- **Hysteresis Deadband**:  
  SMU commands are emitted only if the calculated power target differs by **at least 1 W** from the currently active limit, eliminating continuous bus traffic.
- **Register Generation**:  
  - **APU**: Writes `--tctl-temp`, `--chtc-temp`, `--apu-skin-temp`, `--stapm-limit`, `--fast-limit`, `--stapm-time=64`, `--slow-limit`, `--slow-time=128`, and sets VRM current limits to 300 A (`300000 mA`).
  - **Desktop**: Writes `--tctl-temp`, `--ppt-limit`, and programs TDC/EDC to `int(tdp * 1.33)`.

### 2. Dynamic Curve Optimizer Scaling (`curve_optimiser`)
- **Idle Protection (`load < 5%`)**: Offsets reset immediately to `0`. This eliminates instability, core dropouts, and WHEA errors when cores enter low-power C-states.
- **Peak Compute (`load > 80%`)**: The engine applies the full configured negative offset (`co_max`), maximizing sustained clocks under all-core workloads.
- **Dynamic Intermediate Range (`10% <= load <= 80%`)**: Offsets adjust in increments of 1 if CPU load shifts by more than 10% relative to the prior evaluation tick.
- **Hard Safety Ceiling**: Regardless of configuration, negative offsets are clamped at a maximum boundary of **55**.

### 3. Integrated GPU Dynamic Overdrive (`update_igpu_clock`)
Dynamic graphics adjustments evaluate short (2-sample) and long (8-sample) load windows against platform safety conditions:
- **Prerequisites**: Dynamic clock increases require `temp <= max_temp`, memory controller clock `mem_clk >= 550 MHz`, and core frequency `cpu_clk > min_cpu_clk`.
- **Stepped Acceleration (`igpu_load > 92%`)**:
  - Current clock < 25% of `igpu_max` (`max_clock / 4`): +75 MHz step.
  - Current clock < 33% of `igpu_max` (`max_clock / 3`): +50 MHz step.
  - Current clock < 50% of `igpu_max` (`max_clock / 2`): +35 MHz step.
  - Current clock < 75% of `igpu_max` (`max_clock / 1.33`): +25 MHz step.
  - Current clock >= 75% of `igpu_max`: +25 MHz step.
- **Thermal and Core Priority Throttling**:  
  If temperature exceeds `max_temp` or CPU core clocks fall below `min_cpu_clk`, the engine reduces iGPU frequency in steps of 25 MHz or 50 MHz. This diverts shared electrical and thermal budgets back to CPU compute cores.
- **Deadband**: Updates require an absolute difference of at least **15 MHz** before dispatching SMU frequency tokens.

---

## Runtime Safety, Concurrency, and System Recovery

### Session Locking
When Adaptive Mode initializes, the daemon creates a runtime marker file at `{RUNTIME_DIR}/zentune_adaptive` (typically `/run/zentune_adaptive` or `/run/user/<uid>/zentune_adaptive`). This marker establishes an exclusive session lock across client instances. Stopping the service removes the file cleanly.

### Loop Concurrency Management
While Adaptive Mode runs:
- The **Periodic Reapply Loop** is paused.
- The **Power-State Monitor** (AC/Battery transitions) is paused.
- Manual preset dispatch from the Premade and Custom tabs is locked.

### Suspend and Resume Handling
When the host system wakes from suspend-to-RAM or hibernation, the daemon detects the elapsed timer divergence. Adaptive Mode pauses all hardware adjustments for **5.0 seconds** (`_POST_SUSPEND_WAIT_S`). This settling window ensures that voltage regulators, kernel ACPI drivers, and platform power supplies reach steady state before issuing SMU commands.

### Clean Teardown
Halting Adaptive Mode cleanly unlinks the session lock, terminates telemetry worker threads, and restores the base static configuration saved under `[User] Mode` via `_cmd_apply_saved`.

---

## Configuration Storage and Persistence

Adaptive Mode configuration is split across two storage locations:

### Preset Data (`adaptive.json`)
Preset parameters are stored in `ZenTune/Assets/adaptive.json`:

```json
{
  "Gaming_Adaptive": {
    "max_temp": 95,
    "power": 35,
    "co_max": 25,
    "igpu_min": 400,
    "igpu_max": 1900,
    "min_cpu_clk": 1500,
    "enable_co": true,
    "enable_igpu": true,
    "enable_asus": false,
    "asus_mode": 1,
    "enable_nvidia": false,
    "nv_max_clk": 4000,
    "nv_core_offset": 0,
    "nv_mem_offset": 0,
    "nv_power_limit": 0
  }
}
```

### Daemon Settings (`config.ini`)
The `[Adaptive]` and `[Settings]` sections in `config.ini` govern runtime behavior:
- `[Adaptive] preset`: Name of the active adaptive preset stored in `adaptive.json`.
- `[Adaptive] interval`: Telemetry sample rate in seconds (`1` – `8`).
- `[Settings] AutoStartAdaptive`: When set to `1`, the daemon resumes Adaptive Mode automatically upon service initialization and system boot. If set to `0`, Adaptive Mode does not start automatically after a cold reboot, but recovers automatically across unexpected daemon process restarts via the session lock.
