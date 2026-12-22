# Performance Analysis of Virtual Machines and Containers

## Overview
This project explores the performance differences between Virtual Machines (VMs) and Docker containers through benchmarking and resource analysis.

The study focuses on CPU, memory, disk, network, API performance, startup time, and scalability.

> **Project note:** This repository is organized using reference materials from [Shrushti's CC2 repository](https://github.com/shettisrushti09-sketch/CC2-Performance-Analysis-of-Virtual-Machines-and-Containers). The source code, benchmark data, and screenshots are credited to the original project. The benchmark results have not been independently reproduced in this repository.

## Objectives
- Understand virtualization and containerization.
- Study Docker-based application deployment.
- Analyze CPU and memory performance.
- Compare disk and network performance.
- Examine API response and scalability.
- Understand startup overhead and resource utilization.

## Technologies Used
- Ubuntu 24.04
- Docker
- Python 3
- FastAPI
- Uvicorn
- Sysbench
- FIO
- iPerf3
- Matplotlib
- Pandas

## Project Structure

```text
CC2-Performance-Analysis-of-Virtual-Machines-and-Containers/
│
├── api/
│   ├── README.md
│   ├── Dockerfile
│   ├── main.py
│   └── requirements.txt
│
├── docker/
│   └── Dockerfile
│
├── docs/
│   ├── cpu-info.txt
│   ├── kernel-info.txt
│   ├── memory-info.txt
│   └── storage-info.txt
│
├── results/
│   ├── figures/
│   ├── processed/
│   └── raw/
│       ├── api/
│       └── network/
│
├── screenshots/
│
├── scripts/
│   ├── analyze_api.py
│   ├── analyze_api_scalability.py
│   ├── analyze_disk.py
│   ├── analyze_memory.py
│   ├── analyze_network.py
│   ├── analyze_results.py
│   ├── analyze_scalability.py
│   └── analyze_startup.py
│
└── README.md
```

## Experimental Areas

### 1. CPU Benchmark
Evaluates CPU processing performance using Sysbench.

### 2. Memory Benchmark
Measures memory read/write performance and throughput.

### 3. Disk Benchmark
Studies disk input/output performance using FIO.

### 4. Network Benchmark
Evaluates network throughput using iPerf3.

### 5. API Performance
Uses a FastAPI application with endpoints for health checks, computation, and memory allocation.

### 6. Scalability Analysis
Studies application performance under different concurrency levels.

### 7. Startup Performance
Examines application and container startup behavior.

## Results and Visualizations
The `results/` directory contains:
- `raw/` – Original benchmark output files.
- `processed/` – CSV files containing processed benchmark data.
- `figures/` – Performance graphs and visualizations.

The analysis scripts in `scripts/` are used to process benchmark data and generate graphs.

## System Information
System configuration details are maintained in the `docs/` directory, including CPU, memory, kernel, and storage information.

## Conclusion
This project provides an overview of the performance characteristics of virtual machines and containers across multiple benchmarking categories. It demonstrates how benchmarking tools, Docker, and Python-based analysis can be used to study application and system performance.
