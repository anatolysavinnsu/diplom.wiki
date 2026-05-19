# PlantClassifier

Welcome to the PlantClassifier documentation — a distributed GPU-accelerated system for plant image classification built on Elixir/OTP.

**Key Features:**
- Web interface for image upload (Phoenix)
- Asynchronous processing via Oban + PostgreSQL
- ViT model inference with Bumblebee + EXLA (CUDA)
- Dynamic batching with Nx.Serving
- Horizontal scalability

**Documentation:**
- [[Architecture]] — system components and design
- [[Benchmarks and Deployment]] — how to run tests and deploy