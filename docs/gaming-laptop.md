# Gaming Laptop — Hardware and AI Benchmarks

Test date: January 1, 2027

## Hardware

| Component | Specification |
|---|---|
| CPU | AMD Ryzen 9 8940HX (16 cores, 32 threads) |
| Dedicated GPU | NVIDIA GeForce RTX 5070 Ti Laptop GPU |
| Dedicated VRAM | 12 GB (12,227 MiB reported) |
| Integrated GPU | AMD Radeon 610M |
| RAM | 16 GB Samsung DDR5 (2 × 8 GB), reported 5600 MT/s |
| Storage | 1 TB SSD |
| GPU power limit | 140 W (reported by nvidia-smi) |

## Software

- Windows, PowerShell 5.1
- NVIDIA driver 591.97
- Driver-supported CUDA version 13.1 (not a verification of installed CUDA Toolkit)
- Ollama 0.40.26
- llama.cpp runner

## Method

Each model was tested using the same prompt:

```powershell
ollama run qwen3:8b --verbose "Explain how an FPGA works in 200 words."
```

Substitute qwen3:14b or qwen3:30b-a3b for subsequent tests. Use ollama ps to inspect model placement and context length. Generation speed is Ollama's reported eval rate and includes reasoning tokens.

## Results

| Model | Architecture | Generation (tokens/s) | Total (s) | Load (s) | Generated tokens | Reported footprint | GPU placement |
|---|---|---:|---:|---:|---:|---|---|
| Qwen3 8B | Dense | 83.73 | 9.72 | 0.00208 | 708 | 5.6 GB | 100% |
| Qwen3 14B | Dense | 49.44 | 11.47 | 0.00310 | 554 | 9.6 GB | 100% |
| Qwen3 30B-A3B | MoE | 50.49 | 28.13 | 14.16 | 688 | 19 GB | 54% (prior successful run) |

All three models were observed with a 4,096-token context. The 30B model reported 46% CPU and 54% GPU placement on its first successful run; these percentages describe model placement, not utilization.

## Additional runs and failure history

| Model / attempt | Result | Generation (tokens/s) | Total (s) | Load (s) |
|---|---|---:|---:|---:|
| 14B initial | Passed | 45.34 | 37.23 | 11.75 |
| 30B attempt 1 | Failed during CUDA initialization | — | — | — |
| 30B attempt 2 | Passed | 50.19 | 48.76 | 17.59 |
| 30B attempt 3 | Passed | 50.49 | 28.13 | 14.16 |

The first 30B attempt terminated with Windows exit status 0xc0000409 and the error `CUDA error: shared object initialization failed`. The 8B model subsequently responded successfully. Two later 30B runs succeeded, averaging 50.34 tokens/s. The root cause of the initial failure is unknown.

## Interpretation and limitations

- The 8B and 14B models fit entirely on the GPU at the tested context length.
- The 30B-A3B model uses a mixture-of-experts architecture with approximately 3 billion active parameters per token; its full weights still require memory.
- The 8B and selected 14B runs were warm-model tests. Both successful 30B runs incurred substantial loading time.
- Generated token counts, caching and loading conditions varied; these are exploratory measurements, not controlled statistical comparisons.
- Longer contexts, sustained stability, power consumption under load and response quality have not yet been evaluated.

## Proposed homelab role

The laptop is a secondary AI compute node and candidate temporary STELLA backend. Qwen3 8B is a candidate for everyday requests, 14B for reasoning experiments, and 30B-A3B for larger-model experiments. Final routing decisions require further quality and stability testing. Networking and remote API access remain to be configured.
