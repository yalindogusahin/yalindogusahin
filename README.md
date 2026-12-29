# Yalın Doğu Şahin

**DE & Platform Engineer** — Lausanne, Switzerland
🏢 Tradition SA  ·  Previously Trendyol Tech

---

## About

- 🏢 Platform Engineer @ **Tradition SA**, Lausanne · ex-**Trendyol Tech**
- ⚡ Kafka specialist — HA, automated broker replacement, zero-disruption restarts
- 🤖 Currently: LLM serving on NVIDIA DGX Spark (vLLM, quantization) & AI agents
- 🧊 Building a lakehouse: Iceberg, Polaris, SeaweedFS, Spark on Kubernetes, Trino · cataloging & lineage with OpenMetadata
- 🐘 Apache Spark & Apache Polaris contributor
- 🎤 [Confluent Current 2025](https://current.confluent.io/post-conference-videos-2025/ensuring-client-continuity-in-kafka-high-availability-in-confluent-kafka-lnd25) speaker
- ✍️ [Medium](https://medium.com/@yalin.sahin) author
- 🎸 Guitar & kitesurfing when the terminal is closed

---

## Speaking

| Talk | Event |
|------|-------|
| [Ensuring Client Continuity in Kafka: High Availability in Confluent Kafka](https://current.confluent.io/post-conference-videos-2025/ensuring-client-continuity-in-kafka-high-availability-in-confluent-kafka-lnd25) ⚡ Lightning Talk | [Confluent Current 2025](https://current.confluent.io) — London |

---

## Writing

| Article | Published |
|---------|-----------|
| [Changing Engines Mid-Flight: Automated Kafka Broker Replacements ✈️](https://medium.com/trendyol-tech/automated-kafka-broker-replacement-4376dc01e4d7) | Trendyol Tech · Jun 2025 |
| [Ensuring Client Continuity in Kafka: Handling Broker Restarts with No Disruptions](https://medium.com/trendyol-tech/ensuring-client-continuity-in-kafka-handling-broker-restarts-with-no-disruptions-3d02ce9c117a) | Trendyol Tech · Nov 2024 |

More on [medium.com/@yalin.sahin](https://medium.com/@yalin.sahin).

---

## OSS Contributions

Upstream pull requests to projects I use and care about:

| Project | Contribution |
|---------|--------------|
| [apache/spark-kubernetes-operator](https://github.com/apache/spark-kubernetes-operator) ☕ | [SPARK-58101] Fix misleading `spark.submit.deployMode=cluster` in the Spark Connect example, merged pre-v1.0.0 ([#753](https://github.com/apache/spark-kubernetes-operator/pull/753)) — Apache Spark contributor group member; [SPARK-58691] metrics-scraping ingress for `SparkCluster` worker web ports ([#794](https://github.com/apache/spark-kubernetes-operator/pull/794), in review) |
| [apache/yunikorn-web](https://github.com/apache/yunikorn-web) 🪁 | [YUNIKORN-3657] Clear stale queue levels when a different parent queue is expanded ([#291](https://github.com/apache/yunikorn-web/pull/291), merged as [`d77b7d00`](https://github.com/apache/yunikorn-web/commit/d77b7d00570d2323041f3dd56695563d05999fe9)) |
| [apache/polaris](https://github.com/apache/polaris) 🧊 | `--no-sts` / `--no-kms` on `catalogs update` in the Python CLI, so S3-compatible catalogs (MinIO, Ceph RGW, VAST) can be marked STS/KMS-less after creation ([#5166](https://github.com/apache/polaris/pull/5166)); `kmsUnavailable` support in the [polaris-tools](https://github.com/apache/polaris-tools) console ([#261](https://github.com/apache/polaris-tools/pull/261), in review) |
| [open-metadata/OpenMetadata](https://github.com/open-metadata/OpenMetadata) 🐍 | OpenLineage Kafka connector: materialize CA/client certs to files so SSL actually applies, and mask `saslPassword` across API, UI and Python SDK ([#31294](https://github.com/open-metadata/OpenMetadata/pull/31294)) |
| [seaweedfs/seaweedfs](https://github.com/seaweedfs/seaweedfs) 🐹 | Iceberg REST catalog support for the S3 service ([#8193](https://github.com/seaweedfs/seaweedfs/pull/8193), [#8205](https://github.com/seaweedfs/seaweedfs/pull/8205)) and volume server ingress ([#8084](https://github.com/seaweedfs/seaweedfs/pull/8084)) in the Helm chart |
| [agentgateway/agentgateway](https://github.com/agentgateway/agentgateway) 🦀 | UI fix for virtual API key copy ([#2294](https://github.com/agentgateway/agentgateway/pull/2294)); built-in secret-detector LLM guardrails ([#2423](https://github.com/agentgateway/agentgateway/pull/2423)) and input/output token, TTFT & decode-speed analytics measures ([#4822](https://github.com/agentgateway/agentgateway/pull/4822)) in review |
| [jupyter-server/enterprise_gateway](https://github.com/jupyter-server/enterprise_gateway) 🐍 | `KERNEL_VOLUMES` / `KERNEL_VOLUME_MOUNTS` support for the Spark Operator ([#1430](https://github.com/jupyter-server/enterprise_gateway/pull/1430)) |
| [albond/DGX_Spark_Qwen3.5-122B-A10B-AR-INT4](https://github.com/albond/DGX_Spark_Qwen3.5-122B-A10B-AR-INT4) ⚡ | Q8K asymmetric K/V quantization recipes & attention backend fix ([#4](https://github.com/albond/DGX_Spark_Qwen3.5-122B-A10B-AR-INT4/pull/4)) |
| [jetnet/glm53-flash-nvfp4-tp3](https://github.com/jetnet/glm53-flash-nvfp4-tp3) ⚡ | DFlash2 speculative decoding at TP=3 on 3× DGX Spark, +28% decode throughput over MTP-3 ([#1](https://github.com/jetnet/glm53-flash-nvfp4-tp3/pull/1)) |
| [confluentinc/cp-ansible](https://github.com/confluentinc/cp-ansible) 🧶 | Fix for KRaft controller raft-metrics exposure ([#1900](https://github.com/confluentinc/cp-ansible/pull/1900), in review) |

---

## Projects

| Project | Description |
|---------|-------------|
| [ansible-ai-agent](https://github.com/yalindogusahin/ansible-ai-agent) | LLM-driven cross-host investigation agent for Ansible 🐍 Python |
| [jev-pandas](https://github.com/yalindogusahin/jev-pandas) | Explore pandas dataframes with natural-language filtering, classification, and scoring 🐍 Python |
| [openscribe](https://github.com/yalindogusahin/openscribe) | Free, open-source music transcription app for macOS — waveform view, pitch-preserving slowdown, ±12 semitone transposition 🎸 Objective-C++ |
| [mac_os_tftp_server](https://github.com/yalindogusahin/mac_os_tftp_server) | Start TFTP server on macOS ⭐ 11 |
| [zpe_forti_ipsec](https://github.com/yalindogusahin/zpe_forti_ipsec) | Fortigate & Nodegrid S2S IPsec Tunnel |
| [zpe_tailscale](https://github.com/yalindogusahin/zpe_tailscale) | Nodegrid Tailscale VPN integration |
| [nodegrid_wireguard](https://github.com/yalindogusahin/nodegrid_wireguard) | Wireguard VPN configs for ZPE & clients |
| [zpe_google_authenticator](https://github.com/yalindogusahin/zpe_google_authenticator) | 2FA for ZPE devices via Google Authenticator |
| [zpe_128t](https://github.com/yalindogusahin/zpe_128t) | 128T VM installation with Ansible |
| [zpe_menubar_rumps](https://github.com/yalindogusahin/zpe_menubar_rumps) | macOS menu bar widget for Nodegrid |
| [zpe-paramikoscript](https://github.com/yalindogusahin/zpe-paramikoscript) | Manage connected devices with Python |
| [python_prometheus_client](https://github.com/yalindogusahin/python_prometheus_client) | Ping server & export metrics to Prometheus |
| [k8sconfigmerge](https://github.com/yalindogusahin/k8sconfigmerge) | Kubernetes multiple config merger playbook |
| [ansiblewinrm](https://github.com/yalindogusahin/ansiblewinrm) | Windows WinRM script for Ansible |

---

## Tech Stack

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/-Rust-CE4225?style=flat-square&logo=rust&logoColor=white)
![Go](https://img.shields.io/badge/-Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Ansible](https://img.shields.io/badge/-Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Terraform](https://img.shields.io/badge/-Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kafka](https://img.shields.io/badge/-Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Confluent](https://img.shields.io/badge/-Confluent-F29859?style=flat-square&logo=confluent&logoColor=white)
![Prometheus](https://img.shields.io/badge/-Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![AWS](https://img.shields.io/badge/-AWS-FF9900?style=flat-square&logo=amazonaws&logoColor=white)
![Azure](https://img.shields.io/badge/-Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## GitHub Stats

![GitHub Stats](https://github-profile-summary-cards.vercel.app/api/cards/stats?username=yalindogusahin&theme=tokyonight)
![Top Languages by Repo](https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=yalindogusahin&theme=tokyonight)
![Top Languages by Commit](https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=yalindogusahin&theme=tokyonight)

---

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yalindsahin/)
[![Medium](https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@yalin.sahin)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@yalinsahinn)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-2D2D2D?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/microcan)
