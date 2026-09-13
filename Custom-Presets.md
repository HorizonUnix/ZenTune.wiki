# Custom Presets

The Custom Preset Editor enables direct configuration of AMD System Management Unit (SMU) registers, CPU frequency bounds, Curve Optimizer offsets, NVIDIA GPU clock states, and Linux platform power subsystems. Saved custom profiles integrate throughout ZenTune alongside built-in presets for manual application, automated switching, and background re-application.

For automated profile scheduling across power states, refer to [[Automations]]. For dynamic runtime power scaling, refer to [[Adaptive Mode]]. For daemon configuration keys, refer to [[Configuration]].

---

## Editor Interface and Workflow

Access the editor by selecting tab `2` in the ZenTune TUI or clicking **Custom Presets**.

The editor requires hardware detected as `Amd_Apu` or `Amd_Desktop_Cpu`. On unsupported or non-AMD platforms, tuning sections remain disabled because SMU registers cannot be addressed.

### Control Header

The upper toolbar provides preset lifecycle controls:
- **Saved Presets**: Dropdown list of existing custom configurations. Selecting an entry populates all editor fields.
- **New preset name**: Text input for the profile identifier. When loading an existing preset, its name appears here for editing.
- **Action Buttons**:
  - **Save**: Commits enabled fields to `custom.json`. If a currently loaded preset name is modified, the previous profile is replaced. Saving an active preset triggers immediate daemon re-application.
  - **Apply**: Dispatches current values directly to the SMU via the daemon without writing to disk. Disabled while Adaptive Mode runs.
  - **Duplicate**: Clones the current configuration into a new auto-incremented name (e.g., `Profile (2)`).
  - **Delete**: Removes the active preset from disk. If the profile was assigned to active power modes or automation slots, ZenTune purges those references automatically.

### Parameter Card Anatomy

Parameters appear within collapsible cards containing:
- **Parameter Name and CLI Flag**: The descriptive label and corresponding backend flag.
- **Toggle State**: When disabled, the parameter is omitted from the command string. When enabled, its value is packaged for dispatch.
- **Numeric Field or Dropdown**: Entry box or selection menu clamped to verified hardware boundaries.

---

## Hardware Safety Constraints and Clamping Rules

The editor enforces internal guardrails before generating SMU commands:

1. **Range Clamping**: All inputs are clamped between strict minimum and maximum boundaries defined in `FIELD_DEFS` and `FIELD_DEFS_DT`.
2. **Clock-Pair Consistency**: Six bidirectional clock pairs enforce relational limits (`min <= max`):
   - `min_gfxclk` and `max_gfxclk` (iGPU Clock)
   - `min_cpuclk` and `max_cpuclk` (CPU Clock)
   - `min_fclk` and `max_fclk` (Infinity Fabric Clock)
   - `min_socclk` and `max_socclk` (SoC Clock)
   - `min_vcn` and `max_vcn` (Video Core Next Clock)
   - `min_lclk` and `max_lclk` (Data Launch Clock)  
   Incrementing a minimum above its corresponding maximum pulls the maximum upward. Decrementing a maximum below its minimum pulls the minimum downward.
3. **Clock Range Ceilings**:
   - Integrated GPU clocks (`min_gfxclk`, `max_gfxclk`) scale from 200 MHz up to 3400 MHz to support RDNA 3 and RDNA 3.5 architectures.
   - CPU minimum clocks (`min_cpuclk`) scale up to 4200 MHz.
   - Data Launch Clocks (`min_lclk`, `max_lclk`) scale up to 4200 MHz.
4. **VID Voltage Encoding**: Static CPU core voltage (`--oc-volt`) is translated based on the processor architecture:
   - **Raw mV Families** (`Medusa1`, `Medusa2`, `OlympicRidge`): Voltage passes directly in millivolts.
   - **Modern Families** (Rembrandt, Phoenix, Hawk Point, Sonoma Valley, Strix Point, Strix Halo, Krackan Point, Raphael, Dragon Range, Granite Ridge, Fire Range): Encoded via `(voltage - 1125) / 5 + 1200`.
   - **Legacy Families** (Pre-Rembrandt): Encoded via `round((1.55 - voltage / 1000) / 0.00625)`.
5. **Static Overclocking Tokens**: On desktop processors (`Amd_Desktop_Cpu`), `--oc-clk` and `--oc-volt` tokens are emitted twice to cover both core complex dies (CCDs), followed by dual `--enable-oc` tokens. On APUs, single tokens are emitted.
6. **CCD2 Visibility Guards**:
   - On APUs, CCD2 fields activate only if the processor family is Dragon Range, Fire Range, Strix Halo, or Krackan Point, and the model name contains `Ryzen 9`, `395`, or `390`.
   - On Desktop CPUs, CCD2 fields activate only when the model string contains `Ryzen 9` or `Ryzen Threadripper`.

---

## APU Parameter Reference (`Amd_Apu`)

The APU interface exposes 32 distinct hardware parameters grouped by subsystem:

### Temperature Limits

| Key | Label | CLI Argument | Unit | Default | Min | Max | Step | Internal Scale |
|---|---|---|---|---|---|---|---|---|
| `tctl_temp` | APU Temp Limit | `--tctl-temp` | °C | 95 | 10 | 105 | 1 | Raw; also emits `--chtc-temp` |
| `apu_skin_temp` | Skin Temp Limit | `--apu-skin-temp` | °C | 45 | 8 | 105 | 1 | Multiplied by 256 in SMU |

- **`tctl_temp`**: Temperature threshold for thermal throttling. Also programs `--chtc-temp` (Composite Hysteresis Temperature Control) on modern APUs.
- **`apu_skin_temp`**: Enclosure surface temperature threshold on equipped laptop chassis.

### Power Limits

| Key | Label | CLI Argument | Unit | Default | Min | Max | Step | Internal Scale |
|---|---|---|---|---|---|---|---|---|
| `stapm_limit` | STAPM Power Limit | `--stapm-limit` | W | 28 | 5 | 300 | 1 | Multiplied by 1000 (mW) |
| `fast_limit` | Fast Power Limit | `--fast-limit` | W | 28 | 5 | 300 | 1 | Multiplied by 1000 (mW) |
| `stapm_time` | Fast Boost Duration | `--stapm-time` | s | 64 | 2 | 1024 | 1 | Raw seconds |
| `slow_limit` | Slow Power Limit | `--slow-limit` | W | 28 | 5 | 300 | 1 | Multiplied by 1000 (mW) |
| `slow_time` | Slow Boost Duration | `--slow-time` | s | 128 | 2 | 1024 | 1 | Raw seconds |
| `boost_profile` | AMD Boost Profile | `--_boost-profile` | Index | 0 | 0 | 2 | 1 | 0: Auto, 1: Power Saving, 2: Performance |

- **`stapm_limit`**: Sustained Skin Temperature Aware Power Management ceiling averaged over the tracking period.
- **`fast_limit`**: Short-term burst power limit for initial workload spikes.
- **`stapm_time`**: Exponential time constant governing the fast boost window.
- **`slow_limit`**: Intermediate sustained limit applied after fast boost expires.
- **`slow_time`**: Duration allocated for the slow power window.
- **`boost_profile`**: Internal SMU energy bias setting controlling boost responsiveness.

### Voltage Regulator Current Limits

| Key | Label | CLI Argument | Unit | Default | Min | Max | Step | Internal Scale |
|---|---|---|---|---|---|---|---|---|
| `vrm_current` | CPU TDC Limit | `--vrm-current` | A | 64 | 8 | 300 | 1 | Multiplied by 1000 (mA) |
| `vrmmax_current` | CPU EDC Limit | `--vrmmax-current` | A | 64 | 8 | 300 | 1 | Multiplied by 1000 (mA) |
| `vrmsoc_current` | SoC TDC Limit | `--vrmsoc-current` | A | 64 | 8 | 300 | 1 | Multiplied by 1000 (mA) |
| `vrmsocmax_current` | SoC EDC Limit | `--vrmsocmax-current` | A | 64 | 8 | 300 | 1 | Multiplied by 1000 (mA) |
| `vrmgfx_current` | GFX TDC Limit | `--vrmgfx-current` | A | 64 | 8 | 300 | 1 | Multiplied by 1000 (mA) |
| `vrmgfxmax_current` | GFX EDC Limit | `--vrmgfxmax-current` | A | 64 | 8 | 300 | 1 | Multiplied by 1000 (mA) |

- **`vrm_current` / `vrmmax_current`**: Sustained (TDC) and peak electrical (EDC) limits for the core voltage plane.
- **`vrmsoc_current` / `vrmsocmax_current`**: Sustained and peak current limits for memory controller and fabric rails.
- **`vrmgfx_current` / `vrmgfxmax_current`**: Sustained and peak current limits for integrated GPU execution units.

### Integrated GPU Tuning

| Key | Label | CLI Argument | Unit | Default | Min | Max | Step |
|---|---|---|---|---|---|---|---|
| `max_gfxclk` | Soft Maximum iGPU Clock | `--max-gfxclk` | MHz | 1000 | 400 | 3400 | 25 |
| `min_gfxclk` | Soft Minimum iGPU Clock | `--min-gfxclk` | MHz | 400 | 200 | 3400 | 25 |
| `gfx_clk` | iGPU Clock Target | `--gfx-clk` | MHz | 1000 | 200 | 4000 | 25 |

- **`max_gfxclk` / `min_gfxclk`**: Operating bounds for dynamic graphics frequency scaling.
- **`gfx_clk`**: Fixed boost frequency target applied directly to supported APU generations.

### Curve Optimizer and PBO

| Key | Label | CLI Argument | Unit | Default | Min | Max | Step |
|---|---|---|---|---|---|---|---|
| `pbo_scalar` | PBO Scalar | `--pbo-scalar` | Multiplier | 1 | 1 | 10 | 1 |
| `coall` | All Core Offset | `--set-coall` | Offset | 0 | -50 | 30 | 1 |
| `cogfx` | iGPU Offset | `--set-cogfx` | Offset | 0 | -50 | 30 | 1 |
| `co_ccd1_core1..12` | CCD1 Per-Core CO | `--set-coper` | Offset | 0 | -50 | 30 | 1 |
| `co_ccd2_core1..12` | CCD2 Per-Core CO | `--set-coper` | Offset | 0 | -50 | 30 | 1 |

- **`pbo_scalar`**: Multiplier expanding FIT (Failure In Time) voltage limits for Precision Boost Overdrive.
- **`coall` / `cogfx`**: Voltage/frequency curve offsets across all CPU cores or the iGPU. Negative offsets reduce voltage per frequency bin.
- **`co_ccd1_core*` / `co_ccd2_core*`**: Granular voltage offsets programmed per physical core via packed `ccd:core:offset` tokens.

### Soft Clock Limits

| Key | Label | CLI Argument | Unit | Default | Min | Max | Step |
|---|---|---|---|---|---|---|---|
| `max_cpuclk` / `min_cpuclk` | CPU Core Frequency Bounds | `--max-cpuclk` / `--min-cpuclk` | MHz | 3200 / 400 | 400 | 4200 | 25 |
| `max_fclk` / `min_fclk` | Infinity Fabric Frequency Bounds | `--max-fclk-frequency` / `--min-fclk-frequency` | MHz | 1600 / 400 | 400 | 2000 | 25 |
| `max_socclk` / `min_socclk` | SoC Frequency Bounds | `--max-socclk-frequency` / `--min-socclk-frequency` | MHz | 1600 / 400 | 400 | 2000 | 25 |
| `max_vcn` / `min_vcn` | Video Core Next Frequency Bounds | `--max-vcn` / `--min-vcn` | MHz | 1200 / 400 | 400 | 2000 | 25 |
| `max_lclk` / `min_lclk` | Data Launch Frequency Bounds | `--max-lclk` / `--min-lclk` | MHz | 1600 / 400 | 400 | 4200 | 25 |

---

## Desktop Parameter Reference (`Amd_Desktop_Cpu`)

Desktop platforms replace mobile STAPM and VRM current registers with socket-level limits:

| Key | Label | CLI Argument | Unit | Default | Min | Max | Step | Internal Scale |
|---|---|---|---|---|---|---|---|---|
| `tctl_temp` | Thermal Limit | `--tctl-temp` | °C | 85 | 10 | 95 | 1 | Raw °C |
| `ppt_limit` | PPT Limit | `--ppt-limit` | W | 140 | 8 | 300 | 1 | Multiplied by 1000 (mW) |
| `tdc_limit` | TDC Limit | `--tdc-limit` | A | 160 | 8 | 900 | 25 | Multiplied by 1000 (mA) |
| `edc_limit` | EDC Limit | `--edc-limit` | A | 160 | 8 | 900 | 25 | Multiplied by 1000 (mA) |
| `pbo_scalar` | PBO Scalar | `--pbo-scalar` | Multiplier | 1 | 1 | 10 | 1 | Scaled x100 |
| `coall` | All Core Offset | `--set-coall` | Offset | 0 | -50 | 30 | 1 | 20-bit or HSMP margin |
| `cogfx` | iGPU Offset | `--set-cogfx` | Offset | 0 | -50 | 30 | 1 | 20-bit or HSMP margin |
| `co_ccd1_core1..8`| CCD1 Cores 1..8 | `--set-coper` | Offset | 0 | -50 | 30 | 1 | Packed `ccd:core:val` |
| `co_ccd2_core1..8`| CCD2 Cores 1..8 | `--set-coper` | Offset | 0 | -50 | 30 | 1 | On dual-CCD desktop parts |

- **`ppt_limit`**: Total power delivered through the processor socket.
- **`tdc_limit`**: Motherboard VRM current capability under continuous thermal load.
- **`edc_limit`**: Peak transient current limit available for brief spikes.

---

## Shared Overclocking, NVIDIA GPU, and System Settings

These sections appear on both APU and desktop platforms when supporting hardware is present.

### AMD Ryzen Static Overclocking

| Key | Label | CLI Argument | Unit | Default | Min | Max | Step | Notes |
|---|---|---|---|---|---|---|---|---|
| `oc_clk` | CPU Clocks | `--oc-clk` | MHz | 3200 | 400 | 8000 | 25 | Overrides dynamic boost; triggers `--enable-oc` |
| `oc_volt` | CPU VID | `--oc-volt` | mV | 1200 | 512 | 1450 | 25 | Architecture-specific voltage formula |

### NVIDIA Discrete GPU Controls (via NVML)

ZenTune interfaces directly with `libnvidia-ml.so.1` using `ctypes`, bypassing external shell invocations:

| Key | Label | CLI Argument | Unit | Default | Min | Max | Step | Notes |
|---|---|---|---|---|---|---|---|---|
| `nv_max_clk` | Max GPU Clock | `--_nv` | MHz | 4000 | 400 | 4000 | 5 | `=4000` resets lock; `<4000` locks frequency |
| `nv_core_offset` | GPU Core Offset | `--_nv` | MHz | 0 | -1000 | 4000 | 5 | Modern `_ClockOffset` struct or legacy fallback |
| `nv_mem_offset` | GPU Memory Offset | `--_nv` | MHz | 0 | -1000 | 4000 | 5 | Modern `_ClockOffset` struct or legacy fallback |
| `nv_power_limit` | GPU Power Limit | `--_nv` | W | 0 | 0 | 700 | 1 | Converted from W to mW; dynamic NVML range query |

- **Clock Offsets**: The runner attempts `nvmlDeviceSetClockOffsets` first using the modern `_ClockOffset` structure (`OFFSET_V1`). If unsupported, it falls back to `nvmlDeviceSetGpcClkVfOffset` and `nvmlDeviceSetMemClkVfOffset`.
- **Power Limit**: Input values in Watts are multiplied by 1000 for `nvmlDeviceSetPowerManagementLimit`.

### Linux System Power and Platform Controls

These settings interface with Linux kernel sysfs nodes and system services. They are omitted on macOS.

| Key | Label | CLI Argument | Choices | Path / Interface |
|---|---|---|---|---|
| `power_profile` | Power Profile | `--sys-power-profile` | 0: Power Saver, 1: Balanced, 2: Performance | PPD / TuneD / ACPI sysfs |
| `epp` | Energy Performance Preference | `--sys-epp` | 0: Power, 1: Balance Power, 2: Balance Performance, 3: Performance | `/sys/devices/system/cpu/cpu*/cpufreq/energy_performance_preference` |
| `cpu_boost` | CPU Turbo Boost | `--sys-cpu-boost` | 0: Disabled, 1: Enabled | `/sys/devices/system/cpu/cpufreq/boost` |
| `asus_mode` | ASUS Performance Mode | `--sys-asus-mode` | 0: Silent, 1: Balanced, 2: Turbo | `throttle_thermal_policy` via `asus-wmi` |
| `asus_gpu_eco` | ASUS GPU Eco | `--sys-asus-eco` | 0: dGPU On, 1: dGPU Off (Eco) | `dgpu_disable` via `asus-wmi` |
| `asus_gpu_mux` | ASUS GPU MUX | `--sys-asus-mux` | 0: dGPU Ultimate, 1: Optimus Hybrid | `gpu_mux_mode` via `asus-wmi` (Reboot required) |
| `ccd_affinity` | CCD Affinity | `--sys-ccd-affinity` | 0: All Cores, 1: CCD1 Only, 2: CCD2 Only | `AllowedCPUs` on `user.slice` |

#### Power Profile Backend Prioritization

ZenTune uses a strict three-tier evaluation order when applying `--sys-power-profile`:

1. **Priority 1: `ppd` (`power-profiles-daemon` or `tuned-ppd`)**  
   If `power-profiles-daemon` or the `tuned-ppd` compatibility bridge is running, ZenTune communicates directly via `powerprofilesctl` or system D-Bus. This prevents desktop environments (GNOME, KDE) from conflicting with kernel writes.
2. **Priority 2: `tuned` (`TuneD`)**  
   If TuneD is active without PPD emulation, ZenTune invokes `tuned-adm profile` mapping to `powersave`, `balanced`, or `throughput-performance`.
3. **Priority 3: `sysfs` (Direct Kernel ACPI Interface)**  
   If neither daemon is running, ZenTune writes `low-power`, `balanced`, or `performance` directly to `/sys/firmware/acpi/platform_profile`.

ZenTune applies a **0.5s settling delay** after profile changes across all backends to allow firmware thermal policies to stabilize.

#### ASUS Hardware Safeguards
- **Eco Mode Driver Check**: Disabling the discrete GPU is rejected if active display drivers (`nvidia_drm` or `amdgpu`) hold open references, preventing kernel panics. When re-enabling the dGPU, ZenTune waits a 50ms settling delay before triggering a PCI rescan (`/sys/bus/pci/rescan`).
- **MUX Isolation**: Switching GPU Eco mode is blocked while MUX is set to dGPU Ultimate. Switching MUX mode is blocked while GPU Eco has the dGPU powered down.

---

## JSON Serialization Schema (`custom.json`)

Custom presets are stored at `ZenTune/Assets/custom.json`. Each entry is serialized as a JSON object within an array. To avoid namespace collisions, internal preset keys append the suffix `_custom_preset`, which the UI strips for display.

```json
[
  {
    "name": "Gaming_custom_preset",
    "tctl_temp": {
      "enabled": true,
      "value": 90
    },
    "stapm_limit": {
      "enabled": true,
      "value": 45
    },
    "fast_limit": {
      "enabled": true,
      "value": 54
    },
    "stapm_time": {
      "enabled": false,
      "value": 64
    },
    "coall": {
      "enabled": true,
      "value": -20
    },
    "epp": {
      "enabled": true,
      "value": 3
    },
    "cpu_boost": {
      "enabled": true,
      "value": 1
    }
  }
]
```

---

## Preset Backup and Restore (`zentune_backup.json`)

ZenTune includes full preset archive export and import via `Assets/tuning/backup.py`. The interface is accessible through the **Settings** tab (`7`).

### Archive File Format

The backup file defaults to `~/zentune_backup.json` and bundles both custom and adaptive presets:

```json
{
  "format": "ZenTune Preset Backup",
  "version": 1,
  "created_utc": "2026-09-13T14:35:00.000000+00:00",
  "custom_presets": [
    {
      "name": "Silent_Work_custom_preset",
      "stapm_limit": { "enabled": true, "value": 15 },
      "epp": { "enabled": true, "value": 0 }
    }
  ],
  "adaptive_presets": {
    "Daily_Adaptive": {
      "max_temp": 90,
      "power": 30,
      "co_max": 25,
      "igpu_min": 400,
      "igpu_max": 1800,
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
}
```

### Import Modes
- **Merge (`merge=True`)**: Merges imported presets into existing profiles. If an incoming profile shares an identical name with an existing preset, the incoming preset overwrites the existing profile (`custom[name] = preset`). Non-conflicting existing profiles are preserved.
- **Overwrite (`merge=False`)**: Replaces local `custom.json` and `adaptive.json` files entirely with archive contents.
- **Atomic File Operations**: Imports and exports use temporary files with atomic directory replacement (`cfg.atomic_write`) to prevent file corruption during sudden system shutdowns.

---

## ZenMaster SMU Execution and Mailbox Protocol

When an applied custom preset dispatches hardware commands, `runner.py` tokenizes arguments using `shlex.split()` and splits them into distinct buckets:
- `nvidia_tokens`: Parsed directly by the NVML loader.
- `system_tokens`: Handled by `platformctl.py`.
- `smu_tokens`: Transmitted to `zenmaster.apply`.

### Non-Positive Value Safety Guard
For all SMU parameters other than Curve Optimizer arguments (`set-coall`, `set-coper`, `set-cogfx`), any argument parsed with a non-positive integer (`value <= 0`) is automatically clamped to `--{name}=0` before transmission to avoid undefined hardware behavior.

### Mailbox Routing Architecture

ZenMaster evaluates the detected processor family to route commands to the appropriate hardware mailbox:
- **HSMP (High-Speed Management Port)**: Used on EPYC server, Ryzen Threadripper, and specialized mobile platforms.
- **MP1 Mailbox**: The primary SMU message interface for client desktop and mobile APUs.
- **RSMU Mailbox**: Auxiliary SMU interface handling secondary power domains.

### Return Status Codes

Each command executed against an SMU mailbox returns an explicit hardware status byte:

| Return Code | Enumeration Name | Meaning | ZenTune Handling |
|---|---|---|---|
| `0x01` | `SMU_OK` | Command accepted and executed by firmware. | Logged as success in command panel. |
| `0xFF` | `SMU_FAILED` | Firmware rejected command or parameter value. | Marked as failed; flags `any_rejected = True`. |
| `0xFE` | `SMU_UNKNOWN_CMD` | Opcode undefined on this processor family. | Logged as unknown; skips parameter. |
| `0xFD` | `SMU_REJECTED_PREREQ` | Prerequisite condition unmet (e.g., OC mode disabled). | Rejection reported in Status tab. |
| `0xFC` | `SMU_REJECTED_BUSY` | Mailbox busy or command timed out. | Logged as busy; safe retry possible. |

Results format in the TUI command output as:  
`--stapm-limit [MP1 0x1A] = 28000 -> OK`
