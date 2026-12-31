# Computer A — Primary Compute Workstation

## 1. Overview

Computer A is the primary high-performance compute node within the Distributed AI Homelab. It's designed to support a GPU-accelerated artificial intelligence inference, software development, engineering simulations, gaming, and generative media workloads.

The workstation serves as an experimental and learning device for evaluating local AI performance, hardware utilization, and memory constraints.

## 2. Hardware Specifications

|---|---|
| CPU | AMD Ryzen 9 7950X |
| CPU Architecture | Zen 4 |
| CPU Socket | AM5 |
| CPU Cores / Threads | 16 / 32 |
| GPU | Yeston Atlantis AMD Radeon RX 9070 XT |
| GPU Architecture | RDNA 4 |
| VRAM | 16 GB GDDR6 |
| Motherboard | MSI MAG X670E Tomahawk WiFi |
| RAM | Corsair Vengeance RGB DDR5 White |
| RAM Part Number | CMH64GX5M2B6000C30 |
| RAM Capacity | 64 GB (2 × 32 GB) |
| RAM Rated Speed | 6000 MT/s |
| RAM Configured Speed | 4800 MT/s |
| RAM Rated CAS Latency | CL30 |
| Memory Configuration | Two DDR5 DIMMs |TB NVMe SSD |
| Power Supply | Corsair RM850e (2025), White |
| PSU Capacity | 850 W |
| PSU Efficiency | Cybenetics Gold |
| PSU Standard | ATX 3.1 / PCIe 5.1 Ready |
| PSU Cabling | Fully Modular |
| CPU Cooler | MSI MPG CORELIQUID P22 360 White |
| Cooling Type | All-in-One Liquid Cooling |
| Radiator Size | 360 mm |
| Cooler Display | 2.1-inch LCD, 540 × 540 |
| Radiator Fans | 3 × CycloBlade 7 ARGB |
| Case | TRYX FLOVA ATX, Pink |
| Case Cooling | Integrated Cross-Flow Fan |
| Operating System | Windows 11 |

## 3. System Role

Computer A is intended to handle computationally intensive workloads within the homelab, including:

- Local LLM interface.
- GPU-accelerated parallel computation.
- AI model performance benchmarking.
- Image and video generation.
- Software development and testing.
- Future FPGA accelerator development and integration.

## 4. Initial Hardware Validation

### 4.1 Memory Configuration

**Test date:** December 31, 2026

Installed memory was inspected using Windows Management Instrumentation through PowerShell.

```powershell
Get-CimInstance Win32_PhysicalMemory |
Select-Object Manufacturer, PartNumber,
@{Name="CapacityGB";Expression={$_.Capacity / 1GB}},
Speed, ConfiguredClockSpeed
```

| Parameter | Observed Result |
|---|---|
| Detected Modules | 2 |
| Capacity per Module | 32 GB |
| Total Detected Capacity | 64 GB |
| Configured Transfer Rate | 4800 MT/s |
| Rated Transfer Rate | 6000 MT/s |

Both memory modules were successfully detected. However, the configured transfer rate is below the manufacturer's rated specification.

Future testing will evaluate BIOS memory profile configuration, system stability, and the impact of increased memory bandwidth on AI inference and CPU-intensive workloads.

Memory detection has been verified; comprehensive memory stability testing remains pending.