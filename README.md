# VM Performance, DDoS Simulation & Docker – Nginx Load Testing

> **Environment:** Linux VM (2 vCPU, AMD Ryzen 7 7435HS host, VMware hypervisor)
> **Target service:** Nginx (bare metal + Docker container)
> **Tools:** `lscpu`, `ss`, `ab` (ApacheBench), `htop`, `docker`
> **Result:** 1,000,000 requests completed with 0 failures, ~3,383 req/sec sustained throughput

---

## Overview

This lab chains multiple techniques:

1. **System inspection** — using `lscpu` and `ss` to establish baseline visibility into CPU allocation and exposed network services
2. **DDoS simulation (bare metal)** — using ApacheBench to flood a locally running Nginx instance and observe CPU behavior under load
3. **Containerized comparison** — repeating the same load test against Nginx running inside Docker
4. **Full-scale benchmark** — pushing to 1,000,000 requests to evaluate sustained throughput and stability

---

## Part A – System Inspection

### Step 1 – Identify CPU Architecture

```
lscpu
```

![lscpu output](images/lscpu-output.jpeg)

The output shows **2 vCPUs** (`CPU(s): 2`), running on an underlying host CPU model of **AMD Ryzen 7 7435HS**, with a BogoMIPS value of `6188.21`.

**Key concept:** BogoMIPS is a rough CPU speed benchmark used by the Linux kernel — not a precise performance metric, but a quick sanity check for CPU calibration.

---

### Step 2 – Inspect Listening Ports

```
ss -tulpen
```

![ss -tulpen output](images/ss-tulpen-ports.png)

The `Local Address:Port` column shows each listening socket, and the `Process` column identifies the owning service and PID. Open ports observed: `5353`, `53`, `631` — each mapped to its corresponding process.

**Key concept:** `ss` is the modern replacement for `netstat`, used to inspect socket statistics — essential for identifying what services are exposed on a system before hardening it.

---

## Part B – DDoS Simulation Against Nginx (Bare Metal)

### Step 3 – Install and Start Nginx

```
sudo apt update
sudo apt install nginx-light
sudo systemctl start nginx
```

### Step 4 – Load Test with ApacheBench

```
ab -n 100000 -c 100 127.0.0.1/
```

![DDoS simulation with htop monitoring](images/ddos-htop-nginx.jpeg)

`-n 100000` sends a total of 100,000 requests, `-c 100` runs them across 100 concurrent clients. **CPU load spiked to 100%**, visible in `htop`. Despite the VM's limited allocation (2 vCPUs), the system fully utilized available processing power without crashing.

---

## Part C – Containerized Comparison (Docker)

### Step 5 – Run Nginx in Docker

```
docker run -d -p 80:80 --name test-nginx nginx
docker ps
```

### Step 6 – Repeat the Load Test

```
ab -n 100000 -c 100 http://127.0.0.1/
```

![Docker container running Nginx under load](images/docker-nginx-container.png)

CPU usage under load followed a similar pattern to the bare-metal test, but with **slightly smoother behavior** — attributed to Docker's abstraction layer adding a small amount of overhead that appeared to dampen CPU spikes.

---

## Part D – Full-Scale Benchmark

### Step 7 – 1,000,000 Requests at the Same Concurrency

```
ab -n 1000000 -c 100 127.0.0.1/
```

![ApacheBench full benchmark results](images/ab-benchmark-results.png)

The VM completed all 1,000,000 requests **without crashing or dropping any request**. CPU usage peaked during the test, but the system remained stable throughout.

---

## Benchmark Summary

| Metric | Value |
|---|---|
| Total requests | 1,000,000 |
| Concurrency level | 100 |
| Failed requests | 0 |
| Requests per second | ~3,383 |
| Mean response time | ~29 ms |

---

## Summary

| Task | Tool(s) used | Key takeaway |
|---|---|---|
| CPU inspection | `lscpu` | Confirmed VM's vCPU allocation and host CPU model |
| Port inspection | `ss -tulpen` | Identified all listening services and their owning processes |
| DDoS simulation (bare metal) | `ab`, `htop` | Observed CPU saturation under high concurrent load |
| Containerized comparison | `docker`, `ab`, `htop` | Compared native vs. containerized performance overhead |
| Full-scale benchmark | `ab` | Verified system stability and throughput at 1M requests |

This lab reinforced practical skills in system resource monitoring, load testing methodology, and understanding the performance trade-offs introduced by containerization — all directly relevant to designing and validating cloud infrastructure that needs to handle real-world traffic spikes.

---

*Part of coursework for SKY2100 (Cloud Security). Practical exercises performed independently on a personal lab VM.*
