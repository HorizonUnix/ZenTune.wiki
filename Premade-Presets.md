# Premade Presets

Premade presets provide four factory-calibrated power profiles: **Eco**, **Balanced**, **Performance**, and **Extreme**. Each profile maps directly to firmware-level power, current, and thermal registers through the AMD System Management Unit (SMU). Presets require no manual parameter tuning and activate instantly through the background daemon.

For granular control over individual voltage, power, and clock limits, refer to [[Custom Presets]]. To automate profile switching across power states, refer to [[Automations]].

---

## Navigation and TUI Controls

Access the premade selector by opening tab `1` in the ZenTune terminal user interface (TUI) or clicking **Premade Presets**.

The interface contains:
- **Preset Selection Bar**: Four buttons corresponding to `Eco`, `Balanced`, `Performance`, and `Extreme`. Selecting a profile highlights the button and immediately dispatches the configuration to the daemon.
- **ZenTune Command Output**: A terminal display below the selector that logs the raw argument string, target SMU mailbox, opcodes, register payloads, and firmware return status codes for every dispatched parameter.

If a specific SMU register is unsupported on the active processor family, the firmware rejection is flagged in the command output panel and logged in the **Status** tab (`6`), while all supported registers continue execution without interruption.

---

## Preset Profiles

The power envelope and clock behavior scale across four operational tiers:

| Preset | Operational Target | Typical APU STAPM Range | Typical Desktop PPT Range |
|---|---|---|---|
| **Eco** | Maximum battery life, minimal acoustic output, reduced thermal signature. | 6 W – 15 W | 45 W – 65 W |
| **Balanced** | Default operational baseline balancing responsive boost clocks with sustained thermal efficiency. | 15 W – 35 W | 65 W – 105 W |
| **Performance** | Extended burst duration, elevated sustained power limits, aggressive fan profile alignment. | 28 W – 54 W | 105 W – 170 W |
| **Extreme** | Maximum platform thermal and electrical ceilings for unconstrained compute workloads. | 35 W – 125 W+ | 140 W – 230 W+ |

Actual wattage, current limits, and thermal ceilings assigned to each tier are derived from the physical processor package, SKU suffix, and thermal solution detected during platform initialization.

---

## Baseline Hardware Profiles

During service initialization, ZenTune reads CPUID data, SMU version headers, and DMI chassis tables to assign a matching hardware profile.

```
                  ┌──────────────────────────────┐
                  │  Platform Identification     │
                  │  CPUID, SMU Version, DMI     │
                  └──────────────┬───────────────┘
                                 │
         ┌───────────────────────┴───────────────────────┐
         ▼                                               ▼
┌──────────────────┐                           ┌──────────────────┐
│     Amd_Apu      │                           │ Amd_Desktop_Cpu  │
└────────┬─────────┘                           └────────┬─────────┘
         │                                              │
         ├─► Suffix (U, H, HS, HX, G, GE)               ├─► Architecture (Pre/Post-Raphael)
         ├─► Architecture (Pre/Post-Matisse)            ├─► SKU Tier (X3D, X9, X, Non-X, E)
         ├─► High-Wattage (Dragon Range, Strix Halo)    └─► Thermal Ceiling (85°C vs 95°C)
         └─► OEM Quirks (Framework 13, Framework 16)
```

### Mobile and APU Architectures (`Amd_Apu`)

Mobile APU presets regulate three primary power domains alongside platform skin temperatures and voltage regulator module (VRM) current limits:
- **STAPM Limit**: Sustained power averaged over the tracking time window.
- **Slow Limit**: Secondary intermediate sustained boost limit.
- **Fast Limit**: Short-duration burst power limit.
- **Skin Temperature Limit**: Thermal ceiling for external enclosure sensors.
- **VRM Current Limits**: TDC and EDC current thresholds across CPU, SoC, and GFX voltage rails.

APU profiles are partitioned across architectural generations and power classes:
- **Low-Power U-Series & Mendocino**: Tuned for ultraportable envelopes between 6 W and 28 W.
- **Standard H/HS Series**: Configured for mainstream performance laptops (e.g., Ryzen 5 7535HS, Ryzen 7 7840HS) scaling from 15 W Eco to 55 W Extreme.
- **Performance Mobile (HX Series, Dragon Range, Fire Range)**: High-core-count mobile platforms (e.g., 7945HX) with power envelopes scaling from 35 W Eco, 65 W Balanced, 100 W Performance, up to 125 W Extreme.
- **Strix Halo**: Specialized high-power APU profiles allocating up to 145 W Extreme to sustain both high-count Zen 5 cores and dense RDNA 3.5 compute units.
- **Pre-Matisse vs. Post-Matisse Generations**: Raven Ridge, Picasso, and Renoir platforms use legacy register maps with distinct opcode offsets compared to Cezanne, Rembrandt, Phoenix, and Hawk Point platforms.

### Desktop Processors (`Amd_Desktop_Cpu`)

Desktop presets govern socket-level power delivery and thermal throttling thresholds:
- **Package Power Tracking (PPT)**: Absolute electrical power drawn by the processor package.
- **Thermal Design Current (TDC)**: Sustained current limit delivered by motherboard voltage regulators under thermal equilibrium.
- **Electrical Design Current (EDC)**: Peak transient current limit delivered by motherboard voltage regulators.
- **Thermal Limit (`tctl_temp`)**: Hard ceiling where PROCHOT throttling engages.

Desktop profiles are categorized by processor SKU classification:
- **X3D Series (3D V-Cache)**: Enforces a strict 85°C thermal ceiling across all presets (Eco 65 W, Balanced 85 W, Performance 105 W, Extreme 140 W) to protect the structural silicon bonding layers over the cache dies.
- **High-Power X9 Series (Ryzen 9 12-core & 16-core)**: Post-Raphael processors (Zen 4 and Zen 5) use expanded current tables delivering up to 230 W PPT, 160 A TDC, and 310 A EDC on Extreme, compared to pre-Raphael architectures capped at 170 W PPT.
- **Standard X Series**: Scaled across 65 W, 105 W, and 140 W envelopes with 95°C thermal thresholds.
- **Non-X and E-Series**: 65 W and 45 W baseline parts tuned for high-efficiency operation between 45 W and 105 W PPT.

### Device-Specific Presets (Framework Laptops)

ZenTune includes dedicated DMI-matched profiles for Framework hardware:
- **Framework Laptop 16 with AMD Radeon RX 7700S dGPU (`AMDFrameworkLaptop16Ryzen7040_RX7700S`)**: Tuned specifically for dual-cooling assemblies and AMD SmartShift power allocation, balancing APU package budgets when the discrete RX 7700S GPU draws system power.
- **Framework Laptop 16 Integrated Graphics (`AMDFrameworkLaptop16Ryzen7040`)**: Configured for the standalone APU configuration, allocating thermal headroom directly to the CPU cores and RDNA 3 iGPU.
- **Framework Laptop 13 (`AMDFrameworkLaptop13Ryzen7040_RyzenAI300`)**: Form-factor-optimized power curves tailored to the 13-inch thermal module across both Ryzen 7040 and Ryzen AI 300 series platforms.

---

## Preset Activation and System Synchronization

1. **IPC Transmission**: Selecting a preset sends an IPC request over the UNIX domain socket (`ipc://{RUNTIME_DIR}/zentune.sock`) to the root daemon.
2. **SMU Execution**: The daemon parses preset tokens into raw SMU register payloads and writes them via `zenmaster`.
3. **Platform Profile Synchronization**: If a system power profile backend is active, ZenTune aligns the system-level state:
   - **PPD (`power-profiles-daemon`)**: Signals `powerprofilesctl` or D-Bus to switch to `power-saver`, `balanced`, or `performance`.
   - **TuneD**: Executes `tuned-adm profile` mapping to powersave, balanced, or throughput-performance.
   - **Kernel ACPI Platform Profile**: Writes `low-power`, `balanced`, or `performance` directly to `/sys/firmware/acpi/platform_profile`.
4. **State Persistence**: The active preset name is saved to `config.ini` under `[User] Mode`. If **Apply preset on daemon start** is enabled in `[Settings]`, the daemon restores this profile on system boot.

---

## Operational Constraints

- **Read-Only**: Built-in premade profiles cannot be modified in place. To create variations, load values into [[Custom Presets]] and save under a new name.
- **Adaptive Mode Exclusion**: Manual preset selection is blocked while [[Adaptive Mode]] is active. Stop Adaptive Mode before applying a premade preset.
- **Hardware Support**: ZenTune exclusively interfaces with AMD SMU mailboxes. Systems running Intel processors or unsupported architectures display no premade options.
