# Kubernetes Deployment Strategies ☸️⚡

Modern, practical and battle-tested deployment patterns for Kubernetes

<p align="center">
  <img src="https://img.shields.io/badge/Kubernetes-v1.25+-326ce5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes version" />
  <img src="https://img.shields.io/badge/Deployment%20Strategies-8-important?style=for-the-badge" alt="8 strategies" />
  <img src="https://img.shields.io/badge/Zero--Downtime-✓-success?style=for-the-badge" alt="Zero-downtime" />
</p>

## Quick Navigation 🧭

Strategy                          | Downtime | Traffic Shift       | Rollback | Complexity | Best For
----------------------------------|----------|---------------------|----------|------------|---------------------------------------
[1. Recreate](#1-recreate-)      | Yes      | All at once         | Manual   | ★☆☆☆☆      | Non-critical, fast updates
[2. RollingUpdate](#2-rolling-update-♻️) | No   | Gradual             | Good     | ★★☆☆☆      | Most common workloads
[3. Blue-Green](#3-blue-green-🔵🟢) | No     | Instant switch      | Excellent| ★★★☆☆      | Critical services, fast rollback
[4. Canary](#4-canary-🐤)         | No       | Percentage / header | Excellent| ★★★★☆      | Progressive delivery
[5. Dark Launch / Shadow](#5-dark-launch--shadow-🌑) | No | No production impact| —       | ★★★★☆      | Testing in production
[6. A/B Testing](#6-ab-testing-🔬) | No     | By header / cookie  | Good     | ★★★★☆      | Feature experiments
[7. MaxSurge + MaxUnavailable](#7-fine-tuned-rolling-update-⚙️) | No | Controlled surge    | Good     | ★★☆☆☆      | Resource-constrained clusters
[8. Argo Rollouts](#8-argo-rollouts-🚀) | No   | Advanced canary     | Automatic| ★★★★★      | Advanced progressive delivery

## Comparison Table (2025 perspective)

Strategy         | Built-in K8s | Automatic Analysis | Metric-based Promotion | Native Rollback Window | GitOps Native | Recommended in 2025
-----------------|--------------|--------------------|------------------------|------------------------|---------------|--------------------
Recreate         | ✓            | ✗                  | ✗                      | ✗                      | ✓             | Rarely
RollingUpdate    | ✓            | ✗                  | ✗                      | Limited                | ✓             | Default choice
Blue-Green       | ✗            | ✗                  | ✗                      | Manual                 | ✓             | Still very popular
Canary (native)  | Limited      | ✗                  | ✗                      | Limited                | ✓             | Basic canaries
Argo Rollouts    | ✗            | ✓                  | ✓                      | Excellent              | ★★★★★         | **Recommended** for serious teams
Flagger          | ✗            | ✓                  | ✓                      | Very good              | ★★★★☆         | Great with Istio/Linkerd
Keptn / Keptn v2 | ✗            | ✓                  | ✓                      | Good                   | ★★★★☆         | Declining popularity


```yaml
strategy:
  type: Recreate
