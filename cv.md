---
layout: page
title: CV
permalink: /cv/
---

# DaeBok Choi

**AI Deployed Engineer (Forward Deployed Engineer) · Rebellions**

[andychoi153@gmail.com](mailto:andychoi153@gmail.com) · [LinkedIn](https://www.linkedin.com/in/daebok-choi) · [GitHub](https://github.com/andychoi153-coder) · [Google Scholar](https://scholar.google.com/citations?user=B54fgNAAAAAJ&hl=ko) · [Blog](https://andychoi153-coder.github.io)

Customer-facing AI engineer with eight years across ad-tech backend, data science on Google Cloud, ML engineering, AWS cloud support and founding an LLM startup. At Rebellions I take generative AI from evaluation to production inside enterprise environments, including air-gapped networks: serving LLM/VLM models, building an LLM/VLM API playground for customers to prototype on, and adding the audit logging and prompt logging enterprises need to trust AI in production. I combine hands-on prototyping and demos with technical consulting for engineers and decision makers, and feed what I learn from the field back into the product. Fluent in Korean and English.

## Core strengths

- **Enterprise generative AI integration**: LLM/VLM API-based application prototyping, customer demos and workshops, secure deployment into customer networks
- **AI observability & governance**: audit logging and prompt logging for LLM APIs, request tracing for debugging and evaluation

- **LLM serving & optimization**: vLLM-based serving, prefill/decode and continuous batching, KV cache sizing, quantization (8-bit, 4-bit / MXFP4) with accuracy–latency trade-off measurement
- **Field deployment**: air-gapped installation and updates, customer security and approval processes, on-site validation checklists and automated checks
- **Model enablement**: prioritizing which new models to bring up, re-benchmarking candidates on each customer's own metrics
- **Customer-facing engineering**: technical consulting, launch event support, executive and engineer presentations, PoC-to-product feedback loops
- **Cloud & platform**: Google Cloud (BigQuery, Cloud Composer, Kubeflow Pipelines, Vertex AI Workbench), AWS (EKS, MSK, Kinesis, Redshift, OpenSearch), Kubernetes, Docker, Argo CD, Kafka, Flink, MLflow, Airflow

## Experience

### Rebellions · Seoul, South Korea
**AI Deployed Engineer (FDE)** · Jan 2026 – Present

- Deploy and operate LLM/VLM serving on Rebellions NPU cards in customer environments, owning the work from problem definition through installation, validation and operation.
- Built an **LLM/VLM API playground** so customers can try models through the serving API before committing to an integration; re-implemented application patterns from my earlier work (RAG, document and image understanding, classification) on top of the LLM/VLM API as reference examples for customer prototypes.
- Implemented **audit logging and prompt logging** for the LLM API: recorded who called which model, when and with what settings, and captured prompts and responses so customers can trace issues, evaluate output quality and meet internal compliance and security review.
- Delivered deployments into **air-gapped (closed) networks**: packaged dependencies, models and packages outside so the setup is reproducible; designed the transfer to fit each customer's security policy and approval process instead of working around it; cut on-site time with installation checklists and automated checks; ran incremental, small-diff updates with the scope of shareable diagnostics agreed in advance.
- Fit large models into a **single card's memory budget**: calculated weight and runtime memory, chose between quantization, smaller models and input-length limits, measured latency and capacity before and after under identical conditions, and adopted a change only when accuracy on the customer's own evaluation set stayed within tolerance.
- Prioritized **model enablement** (bringing new models up on our card and software stack) by customer demand, market demand (Hugging Face Hub usage) and enablement difficulty, such as new operators or attention variants; re-measured public leaderboard candidates against each customer's metrics (charts and layout, tables and formatting, code and terminal agents), since the best model differs by customer.
- Ran **PoC branches ahead of the product roadmap** (quantization, model enablement, performance optimization), shared previews to collect customer input before launch, and back-merged only generalized, reviewed changes into the main product.

### Lambda Service · Seoul, South Korea
**Founder & CTO** · Sep 2023 – 2025

- Built an LLM-based question-bank generation product with three co-founding engineers, including a RAG system (LangChain, Pinecone, embeddings, Streamlit).
- Trained and deployed a Transformer-based math subject classifier and a YOLO-based worksheet problem recognizer (F1 98.86%).
- Designed a cost-efficient PoC architecture on Kubernetes microservices; built about ten services with Argo CD, Rancher, EKS, Vercel and React; set up an on-premise GPU server for training and serving.
- Pitched IR deck and live demo to 500 Global investors, ranking in the top 10% of 200+ teams; presented at the Gyeonggi Science Promotion Agency demo day.

### Amazon Web Services · Seoul, South Korea
**Cloud Support Engineer, Analytics** · Jul 2022 – Sep 2023

- Supported enterprise customers on Amazon MSK (Kafka), Kinesis Firehose, Kinesis Analytics (Flink), Redshift and OpenSearch.
- Supported Infrastructure Event Management (IEM) for high-stakes customer service launches, including fintech and large retail platforms.
- Ran external technical consulting sessions on streaming architecture for enterprise customers and SI partners (CSAT 4.6/5); published AWS re:Post articles on IoT Core and MSK.

### Market Kurly · Seoul, South Korea
**ML Engineer, Tech Lead** · Nov 2021 – Jul 2022

- Led recommendation projects: architected MLOps on EKS with MLflow and Airflow for the data science team; served related-product, personalized (Amazon Personalize) and multi-armed-bandit home-collection recommendations.
- Led logistics optimization: picking and packing lead-time prediction, an experimental server for logistics algorithms (Flink, Kafka, PostgreSQL), inbound productivity causal analysis, and a Spring Boot optimization server.

### HyperConnect (Match Group) · Seoul, South Korea
**Data Scientist** · Sep 2019 – Nov 2021

- Ran the data science stack entirely on **Google Cloud**: analytics and feature data in BigQuery, pipeline orchestration on Cloud Composer (managed Airflow), model training pipelines on Kubeflow, and experimentation in Vertex AI Workbench.
- Architected an ML promotion-targeting system on Kubernetes (GKE), Airflow and MLflow; built stratified-sampling A/B testing.
- Built an LSTM buying-user classifier (AUROC 0.87) that lifted sales 14% in non-buyer segments; contextual-bandit promotion personalization; sales forecasting (Prophet + LSTM ensemble).
- Modeled Azar user engagement (HMM) and matching-network formation (Barabási–Albert); built dynamic pricing to balance matching by time and country.

### IGAWorks · Seoul, South Korea
**Software Engineer** · Dec 2017 – Sep 2019 · **Data Scientist Intern** · Jul 2016 – Aug 2017

- Integrated ad platforms (Google, Kakao, Samsung) and trackers (AppsFlyer, Branch) with the DSP via OpenRTB (IAB standards).
- Refactored the DBMS architecture to Redis and S3, saving $200/day and improving response rate by 10%; built logging ETL on Firehose, Kinesis, Lambda, Glue and Athena; migrated the DSP tracker and bidder from C# to Python on ECS.
- As an intern: ad-fatigue research, Ad Exchange abusive-publisher classifier, CTR prediction with field-aware factorization machines.

## Talks & writing

- 2026 · **FDE Field Forum**, "Ambiguous Boundaries, Clear Ownership: How FDEs Solve Problems in the Field" (30 min)
- 2026 · Technical blog: [vLLM serving series (6 parts)](https://andychoi153-coder.github.io/series/), [Will Kubernetes and Docker stay the "OS" in the LLMOps era?](https://andychoi153-coder.github.io/tech/2026/11/30/kubernetes-after-llmops/), and AI infrastructure economics
- 2024 · IR deck and demo, 500 Global; Gyeonggi Science Promotion Agency demo day
- 2023 · Streaming architecture consulting sessions for enterprise customers (AWS)
- 2021 · Keynote, Kurly engineering meetup

## Education & publication

- **Ajou University**, B.S. in Physics and B.S. in Computer Engineering · 2013 – 2018
- Undergraduate researcher, Physics and Energy Systems Research Lab (Prof. Jieun Lee) · 2015, 2017
- G. Noh, **D. Choi**, J.-H. Kim, D.-G. Im, Y.-H. Kim, H. Seo, J. Lee, "Stark tuning of single-photon emitters in hexagonal boron nitride," *Nano Letters* 18(8), 4710–4715 (2018)

## Skills & languages

Python, SQL, C#, PyTorch/TensorFlow, scikit-learn, vLLM, LangChain, RAG, Google Cloud (BigQuery, Cloud Composer, Kubeflow, Vertex AI Workbench, GKE), AWS, Kubernetes, Docker, Argo CD, Kafka, Flink, Redis, MLflow, Airflow · English (professional working proficiency), Korean (native)
