# Architecture of PlantClassifier

**Distributed GPU-accelerated plant image classification on Elixir/OTP**

## Goal

Increase the efficiency of a bioinformatics platform by introducing GPU utilization mechanisms and integrating a machine learning pipeline.

## Stack

- **Elixir / Phoenix / Oban** – web interface and asynchronous job queue
- **Nx / EXLA (CUDA)** – tensor computation and GPU inference
- **Bumblebee** – model loading and inference for Vision Transformer (`nateraw/vit-base-beans`)
- **PostgreSQL** – data storage and Oban queue backend

## Architecture

The system consists of two node types communicating via a shared database:

- **Web node (CPU):** Phoenix accepts HTTP requests, creates jobs in Oban, serves status/history API.
- **GPU worker:** runs the `gpu` queue, loads the model once into ETS, and performs inference via `Nx.Serving` with dynamic batching.

New GPU workers can be added at any time by connecting to the same database — no reconfiguration of existing nodes is required.

## Dynamic Batching

- **Parameters:** `batch_size=8`, `batch_timeout=50ms`
- **How it works:** requests from multiple Oban workers are accumulated into batches and sent to the GPU in a single call, improving GPU utilization and throughput.
- **Outcome:** under optimal load GPU utilization reaches 85–100%, throughput reaches 33 inf/s.

## Scalability

- **Horizontal:** add new GPU workers (servers with GPU) without configuration changes.
- **Vertical:** dynamic batching allows efficient use of a single GPU without duplicating the model in memory (O(1) memory).

## Experimental Results

| Metric | Our system | NVIDIA Triton (config_12) |
|--------|------------|---------------------------|
| Throughput | 33 inf/s | 42.6 inf/s |
| p99 Latency | 1.3 s | 3.3 s |
| GPU Memory | 1096 MB | 2347 MB |
| Memory scaling | O(1) | O(n) |