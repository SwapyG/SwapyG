# Swapnil Gaikwad

**Software Engineering · Data Analytics · Data Engineering · AI Systems**

I built [Helmric](https://github.com/SwapyG/helmric-gateway) to check AI-generated answers against source documents. I also build data pipelines, analyse customer behaviour and optimise machine learning models for NVIDIA GPUs and Apple Silicon.

I hold a **Master of Data Science** from the **University of Western Australia**.

[LinkedIn](https://www.linkedin.com/in/swapyg/) · [Email](mailto:swapnilg768@gmail.com) · [Helmric](https://helmric.com/)

## AI infrastructure and backend engineering

### [Helmric — AI verification and accountability](https://github.com/SwapyG/helmric-gateway)

As Helmric's **sole engineer**, I built the backend with `Python`, `FastAPI`, `PostgreSQL` and `Redis`. I also built a `Rust` verifier so reviewers can check signed audit records offline.

- **Claim verification** — I evaluated the verifier on **101 internal cases**. In a separate insurance case study, I traced two unsupported claims to a policy endorsement the search system had missed.
- **Model routing** — For supported workflows, the gateway tries a local model first and escalates when the answer fails a verification check.
- **Load testing** — The gateway handled **128 requests per minute without errors** in a synthetic test.

### [Persistent memory for AI agents](https://github.com/SwapyG/episodic-memory)

I built **seven Model Context Protocol (MCP) tools** with `Python` and `SQLite FTS5` so coding agents can search previous decisions and resume work after a restart.

[Try the offline example](https://github.com/SwapyG/episodic-memory/blob/master/docs/DEVELOPER_QUICKSTART.md) without a model or a paid service.

## Data engineering and analytics

### [Australian road safety data warehouse](https://github.com/SwapyG/Data_Warehousing_UWA)

My teammate and I combined **four datasets** in a PostgreSQL warehouse with **eight dimensions**. We used Python and pandas to clean the data, then SQL to compare crash patterns across road types and regions.

**Key finding** — Remote national and state highways scored highest on our composite risk measure.

### Real-time financial fraud detection

I built a streaming pipeline with `Apache Kafka` and `Spark Streaming` on `AWS EMR`. It flagged suspicious transactions using transaction amount, credit score and location, and stored records in HBase.

### Customer retention

At Teleperformance, I used **SQL and Excel** to investigate recurring customer escalations. I led a broadband service improvement initiative that helped **reduce churn by 20%**.

## Machine learning and performance engineering

### [GPU-optimised diffusion model](https://github.com/SwapyG/GPU-Optimized-Diffusion-Model)

I wrote custom CUDA C++ kernels and integrated NVIDIA TensorRT. The repository includes this sample benchmark.

| Implementation | Runtime | Speedup vs. PyTorch |
| --- | ---: | ---: |
| PyTorch | 12.35 s | 1.00x |
| Custom CUDA kernels | 4.82 s | 2.56x |
| NVIDIA TensorRT | **2.78 s** | **4.44x** |

### [Apple Silicon inference](https://github.com/SwapyG/GPU_Optimized_Diffusion_Model_For_Apple_Silicon)

On an Apple M1, generating 16 MNIST images took **5–6 seconds with Core ML**, 11–12 seconds with PyTorch MPS and about 17 seconds with my custom Metal kernel.

### Acoustic traffic monitoring

I used signal processing and machine learning to classify vehicles from roadside audio and explored **spiking neural networks** for low-power monitoring.
