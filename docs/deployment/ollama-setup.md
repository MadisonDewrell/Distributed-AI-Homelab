# Local AI Inference Environment

## Overview

Computer A hosts local AI inference environment using Ollama and AMD GPU acceleration.

## System Configuration

| Component | Configuration |
|---|---|
| Operating System | Windows 11 |
| CPU | AMD Ryzen 9 7950X |
| GPU | AMD Radeon RX 9070 XT |
| VRAM | 16 GB GDDR6 |
| System Memory | 64 GB DDR5-4800 |
| Inference Runtime | Ollama 0.40.26 |
| Python | 3.13.17 |

## Installation

Install Ollama using Windows Package Manager: winget install Ollama.Ollama

Verify installation: ollama --version

## Model Deployment

Download and execute the initial test models:

    ollama run qwen3:8b
    ollama run qwen3:14b
    ollama run qwen3:30b-a3b

## GPU Acceleration

Inspect active model placement: ollama ps

Initial testing confirmed GPU-accelerated inference
on the AMD Radeon RX 9070 XT.

## Performance Monitoring

Enable detailed inference statistics within an
interactive Ollama session: /set verbose

Recorded metrics include total execution time,
prompt evaluation throughput, generation throughput,
and generated token count.

## Future Integration

The inference runtime will eventually be used by STELLA
through a local API, supporting centralized model
selection and workload management.