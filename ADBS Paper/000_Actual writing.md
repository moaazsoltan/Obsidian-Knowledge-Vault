---
tags:
aliases:
created: 2026-04-06 18:11:02
modified: 2026-04-06 22:42:06
visit-later: true
parent:
uid:
---
# Disaggregation and Serverless Design in Cloud-Native Databases: A Survey of Architectures, Trade-offs, and Open Problems across OLTP and OLAP Systems

## Project Porposal
Over the recent years cloud databases have witnessed a drastic shift from monolithic architecture to disaggregated architecture where compute, memory and storage are decoupled into independently scalable resource pools connected via high-speed networks instead of being physically tethered. This is an on going transformation that is multi layered and has gone through various evolution as the granularity and tiers of disaggregation vary according to applications and needs.
Despite significant progress for applications there is no clear generalized comparison of how disaggregation and serverless design are implemented and trade-offs across OLAP and OLTP systems. This paper systematically reviews and compares major production systems across both workload types while analysing architectural design choices, optimization strategies and trade-offs. While recent literature, both surveys and research, have examined isolated architecture for specific ecosystems no work exists that offers a unified comparative analysis of disaggregation and serverless design with a focus on OLTP and OLAP.
The key systems covered are: Aurora, Socrates, PolarDB Serverless (OLTP), Snowflake, Redshift and Polaris (OLAP).
The survey identifies several open problems in the field, including multi-writer disaggregation, fine-grained serverless scaling, memory disaggregation across workload types, multi-cloud portability, and the integration of emerging hardware such as RDMA.

## Criteria
### The problem field should be a hot topic (20+ papers in last 5 years)
Countless papers are written on disaggregation in cloud-native architecture and databases as it has become an industry standard for most software companies and OLTP & OLAP applications. It is one of the most actively researched and discussed topics especially with the emergence of AI where data centres and disaggregated computation units are becoming the foundation such services. In fact the emergence of AI as encouraged a steady trend of more proactive research this area and as AI and SaaS gets bigger and more dominant cloud architecture is becoming more prevalent and an area of deep interest to optimise and explore. From the industry, systems from AWS, Microsoft, Alibaba, and Google all publishing architectural papers in this space within this period Within the last five years alone, major production systems such as Amazon Aurora Serverless, PolarDB Serverless, Amazon Redshift, and Polaris have each been the subject of dedicated research papers published at top venues including SIGMOD and VLDB

### There should not be a survey within the last 5 years, or you can clearly differentiate yours
Two papers that survey similar topic exist however they address a different scope and were either too broad or too narrow. 

Dong et al. - Cloud-Native Databases: A Survey offers a broad, comprehensive technical survey to cloud-native landscape including data protection and ML integration without focusing on the intricate aspects of disaggregation. However, it does not offer any comparative analysis of disaggregation or serverless design. 

Whereas Yu - Disaggregation: A New Architecture ultimately offers an in-depth understanding of how disaggregation operates on a lower level while abstracting away all complexities of implementation and scoping out  the issues or challenges that must be overcome but simply brought up as a direct side effect of cloud-native databases that utilise disaggregation.
Yu addresses disaggregation as an architectural trend but remains a short perspective paper that doesn't compare product systems or serverless resource management trade-offs across workload types,

### Biblography
- Verbitski, Alexandre, et al. "Amazon Aurora: Design Considerations for High Throughput Cloud-Native Relational Databases." _Proceedings of the 2017 ACM International Conference on Management of Data (SIGMOD '17)_, ACM, 2017, pp. 1041–1052.
- Antonopoulos, Panagiotis, et al. "Socrates: The New SQL Server in the Cloud." _Proceedings of the 2019 International Conference on Management of Data (SIGMOD '19)_, ACM, 2019, pp. 1743–1756.
- Cao, Wei, et al. "PolarDB Serverless: A Cloud Native Database for Disaggregated Data Centers." _Proceedings of the 2021 International Conference on Management of Data (SIGMOD '21)_, ACM, 2021.
- Dageville, Benoit, et al. "The Snowflake Elastic Data Warehouse." _Proceedings of the 2016 International Conference on Management of Data (SIGMOD '16)_, ACM, 2016, pp. 215–226.
- Armenatzoglou, Nikos, et al. "Amazon Redshift Re-invented." _Proceedings of the 2022 International Conference on Management of Data (SIGMOD '22)_, ACM, 2022.
- Aguilar-Saborit, Josep, et al. "POLARIS: The Distributed SQL Engine in Azure Synapse." _Proceedings of the VLDB Endowment_, vol. 13, no. 12, 2020, pp. 3204–3216.
- Dong, et al. "Cloud-Native Databases: A Survey." _(confirm full author list and venue in Zotero)_
- Yu, Xiangyao. "Disaggregation: A New Architecture for Cloud Databases." _Proceedings of the VLDB Endowment_, vol. 18, no. 12, 2025, pp. 5527–5530.
- Barnhart, Bradley, et al. "Resource Management in Aurora Serverless." Amazon Web Services, 2023.
- Poppe, Olga, et al. "Moneyball: Proactive Auto-Scaling in Microsoft Azure SQL Database Serverless." _Proceedings of the VLDB Endowment_, vol. 15, 2022.
- König, Arnd Christian, et al. "Tenant Placement in Over-subscribed Database-as-a-Service Clusters." _Proceedings of the VLDB Endowment_, vol. 15, 2022.
- Arora, Pankaj, et al. "Flexible Resource Allocation for Relational Database-as-a-Service." _Proceedings of the VLDB Endowment_, vol. 16, 2023.
- Tan, et al. "Choosing a Cloud DBMS: Architectures and Tradeoffs." _(confirm full details in Zotero)_


