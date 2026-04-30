---
tags:
aliases:
created: 2026-04-05 21:29:56
modified: 2026-04-06 09:53:00
visit-later: true
parent:
uid:
---
# Cloud-Native Databases: A Survey

## Part 1: Review of Related Papers

### 1. Dong, Haowen, et al. "Cloud-Native Databases: A Survey."
**Summary** Dong et al. provide a comprehensive exploration of the evolution from "cloud-hosting" to "cloud-native" database architectures. While cloud-hosting essentially involves moving traditional monolithic databases to virtual machines in the cloud, cloud-native systems are built to leverage cloud-specific features like high elasticity and availability. The core innovation discussed is the disaggregation of compute and storage, which allows resources to scale independently. Dong et al. categorize these developments into two primary fields: Online Transaction Processing (OLTP) and Online Analytical Processing (OLAP).

For OLTP, the authors identify three distinct architectural tiers: disaggregated compute-storage, compute-log-storage, and compute-buffer-storage. They highlight techniques such as "the log is the database," where write amplification is reduced by only sending redo logs to the storage layer. In the OLAP realm, the survey distinguishes between two-layer compute-storage models and three-layer models that include a shuffle memory pool to handle complex joins more efficiently. The paper further delves into advanced techniques including metadata-based optimizations (like zero-copy cloning and time-traveling), serverless computing models (FaaS vs. database instances), and the integration of machine learning to optimize database kernels (AI4DB). Dong et al. conclude that while cloud-native databases have matured, challenges remain in multi-writer support, fine-grained serverless scaling, and cross-cloud data services.

**Drawbacks** While the survey is technically exhaustive in its taxonomy, it lacks empirical or quantitative comparisons between the systems it describes. For instance, while it notes that compute-buffer-storage architectures like PolarDB provide better read performance, it does not provide benchmark data to illustrate the specific latency trade-offs compared to simpler disaggregated models. Additionally, the discussion on machine learning integration is somewhat high-level; the authors acknowledge that many implementation details for ML-driven data selection in commercial systems like AlloyDB remain undisclosed. The paper also focuses heavily on established cloud vendors, offering less insight into how open-source alternatives might implement these disaggregated designs without proprietary cloud hardware.

**How this paper differs** Dong et al. provide a broad, horizontal survey of the entire cloud-native landscape, covering both OLTP and OLAP systems and a wide range of secondary features like data protection and ML. In contrast, my planned research is more specialized, focusing specifically on the architectural trade-offs of disaggregation and serverless design within OLTP environments. While Dong et al. categorize general architectures, my work will analyze the specific performance implications of resource management techniques in serverless databases, synthesizing how production systems balance elasticity against the performance penalties of disaggregated memory and storage.

---

### Bibliography (MLA Style)

Dong, Haowen, et al. "Cloud-Native Databases: A Survey." _IEEE Transactions on Knowledge and Data Engineering_, vol. 36, no. 12, Dec. 2024, pp. 7772-91.

How do you plan to handle the lack of quantitative data in current literature when performing your own synthesis of these production systems?
___

### Summary
Dong et al. provide a comprehensive exploration of the evolution and subsequent transformation from "cloud-hosting" to "cloud-native" database architectures. While cloud-hosting essentially involves moving traditional monolithic databases to virtual machines in the cloud, cloud-native systems are built to leverage and exploit cloud-specific features like high elasticity and availability. The core innovation discussed is the disaggregation of compute and storage, which allows resources to scale independently (compute, storage and memory). Dong et al. (2024) categorize these developments into two primary fields: Online Transaction Processing (OLTP) and Online Analytical Processing (OLAP).

In an OLTP system, the goal is concurrency (handling many users at once) and atomicity (making sure a transaction doesn't fail halfway through).
In an Online Analytical Processing (OLAP) the goal is to allows users to analyse information from multiple database systems at the same time.

For OLTP, the authors identify three distinct architectural tiers: disaggregated compute-storage, compute-log-storage, and compute-buffer-storage. They highlight techniques such as "the log is the database," where write amplification is reduced by only sending redo logs to the storage layer. In the OLAP realm, the survey distinguishes between two-layer compute-storage models and three-layer models that include a shuffle memory pool to handle complex joins more efficiently. The paper further explored advanced techniques including metadata-based optimizations (like zero-copy cloning and time-traveling), serverless computing models (FaaS vs. database instances), and the integration of machine learning to optimize database kernels (AI4DB). Dong et al. (2024) conclude that while cloud-native databases have matured, challenges remain in multi-writer support, fine-grained serverless scaling, and cross-cloud data services

### Drawbacks
While the survey is technically exhaustive in its taxonomy, it lacks empirical or quantitative comparisons between the systems it describes. For instance, while it notes that compute-buffer-storage architectures like PolarDB provide better read performance, it does not provide benchmark data to illustrate the specific latency trade-offs compared to simpler disaggregated models. Additionally, the discussion on machine learning integration is high-level; the authors acknowledge that many implementation details for ML-driven data selection in commercial systems like AlloyDB remain undisclosed. The paper also focuses heavily on established cloud vendors, offering less insight into how open-source alternatives might implement these disaggregated designs without proprietary cloud hardware.

### How this paper differs
Dong et al. (2024) provide a broad, horizontal survey of the entire cloud-native landscape, covering both OLTP and OLAP systems and a wide range of secondary features like data protection and ML. In contrast, my planned research is more specialized, focusing specifically on the architectural trade-offs of disaggregation and serverless design within OLTP environments. While Dong et al. (2024) categorize general architectures, my work will analyze the specific performance implications of resource management techniques in serverless databases, synthesizing how production systems balance elasticity against the performance penalties of disaggregated memory and storage.
