# Femi Akinlotan

SRE / platform engineer in London, building reliability tooling for LLM inference systems.

## About me

Away from the terminal: God, family, and tennis - in that order.

## What I'm building

**[llm-slo-bench](https://github.com/crypticseeds/llm-slo-bench)** - a single-binary Go load generator and SLO gate for OpenAI-compatible streaming endpoints. Measures semantic TTFT directly from live SSE streams (not just connection latency), keeps HDR histograms for accurate tail-latency reporting, and exits non-zero on SLO breaches so CI pipelines can block performance regressions before they ship.

**[sre-inference-gateway](https://github.com/crypticseeds/sre-inference-gateway)** - a Python/FastAPI gateway in front of OpenAI-compatible backends. Weighted routing, circuit breaking, and load shedding, with failover verified to produce zero client-visible errors under load.

**[concurrent-job-queue](https://github.com/crypticseeds/concurrent-job-queue)** - a Go job queue on Redis Streams and PostgreSQL, deployed to Kubernetes, built around consumer groups and idempotent processing rather than a naive worker-pool.

**[tfl-journey-expense-calculator](https://github.com/crypticseeds/tfl-journey-expense-calculator)** - a deployed service that reconciles TfL journey data against expense claims, instrumented end-to-end with Langfuse.

## Currently

- Deploying and benchmarking open-weight models on vLLM and SGLang across RunPod, Modal and AWS GPU instances - tuning serving configurations and measuring latency, throughput and cost trade-offs under load.
- Running a k3s cluster across Raspberry Pi hardware as a home lab for multi-agent systems work.

## Stack

AWS, Kubernetes, Terraform, Go, Python, vLLM, SGLang, RunPod, Prometheus, Grafana, OpenTelemetry, MCP, Langfuse, LangGraph.

## Collaboration

Open to collaborating across the LLM inference stack:

- Serving and benchmarking
- Monitoring and observability
- Inference infrastructure
- Large-scale distributed deployments

## Contact

London, UK · [linkedin.com/in/crypticseeds](https://linkedin.com/in/crypticseeds)
