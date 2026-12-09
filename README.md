#KubePivot

> **基于 Kubernetes 的微服务全栈交付与全链路可观测体系**
> *A Full-Stack Cloud-Native Delivery & Observability System for Offline Environments.*

[![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.28.2-blue?logo=kubernetes)](https://kubernetes.io/)
[![GitOps](https://img.shields.io/badge/GitOps-ArgoCD-orange?logo=argo)](https://argoproj.github.io/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.1.5-brightgreen?logo=springboot)](https://spring.io/)
[![Observability](https://img.shields.io/badge/Observability-Prometheus-red?logo=prometheus)](https://prometheus.io/)

## 📖 项目简介 (Introduction)

在完全隔离、无公网出口的纯内网裸金属环境中，如何落地企业级云原生 DevOps 流程？
本项目从零构建了一套覆盖**「基础设施即代码 ➔ 离线镜像流转 ➔ K8s 编排 ➔ GitOps 自动交付 ➔ 全链路监控告警 ➔ 边缘内网穿透」**的五层云原生全栈体系。

**核心挑战与解决**：
- **无外网、无镜像源** ➔ 自建 `Docker(WSL) -> Save tar -> ctr inject` 纯离线镜像流转链路。
- **手工部署易出错** ➔ 引入 Gitea Actions 构建，结合 Argo CD 实现声明式 GitOps 自动交付。
- **黑盒运行、排障困难** ➔ 构建 Prometheus + Grafana 监控底座，深度穿透至 JVM 层级。
- **内外网隔离** ➔ 基于 FRP 实现基于 Secret 加密的安全单向穿透。

---

## 🏗️ 系统总体架构 (Architecture)

系统采用标准五层架构，自下而上实现彻底解耦：

```mermaid
flowchart TB
    subgraph Edge["边缘接入层"]
        FRPS["Lolia FRP Server"] -.->|加密隧道| FRPC["frpc Client (Pod)"]
        FRPC --> SVC["业务 Service"]
    end

    subgraph Biz["微服务业务层"]
        UI["Spring Boot (DailyJournal)"] --> DB[("MySQL")]
        UI --> Cache[("Redis")]
    end

    subgraph CI_CD["CI/CD 与 GitOps 供应链"]
        Gitea["Gitea Repo"] --> Actions["Gitea Actions (CI)"]
        Actions --> Buildah["Buildah 构建镜像"]
        Argo["Argo CD (CD)"] -.->|自动同步| K8s["K8s Cluster"]
    end

    subgraph Observe["全链路可观测层"]
        Prom["Prometheus"] --> Graf["Grafana"]
        Prom --> Alert["Alertmanager (Email)"]
    end

    subgraph K8sBase["Kubernetes 编排底座层"]
        CP["Control Plane (master)"]
        WN["Worker Nodes (node1/node2)"]
    end

    Edge ==> Biz
    Biz ==> K8sBase
    CI_CD -.->|GitOps 交付| K8sBase
    Observe -.->|指标采集| Biz & K8sBase
