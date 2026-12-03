# Sanskriti Jain

Master's student in Intelligent Interactive Systems at Universität Bielefeld. I build systems that combine AI models with the infrastructure around them, retrieval pipelines, APIs, monitoring, rather than stopping once something works in a notebook.

Background in speech recognition, multimodal retrieval, and full-stack ML systems.

## Projects

**[InspectAI](https://github.com/sanskritijain1/inspect-ai)** — Full-stack visual defect-inspection system built on EfficientAD anomaly detection. Compared four modeling approaches on MVTec AD 2 before selecting EfficientAD (0.850 AUROC) for production, calibrated a decision threshold without leaking test labels, and deployed it as five Docker Compose services (API, database, MLflow, Prometheus, Grafana) with CI and schema migrations.
`Python` `FastAPI` `PostgreSQL` `MLflow` `Docker` `Prometheus` `React`

**[Lifelog Memory System](https://github.com/sanskritijain1/lifelog-memory-qa)** — Multimodal search over long egocentric video using natural language. Combines LaViLa video-language embeddings with FAISS retrieval, using a frame-first approach that finds the strongest matching moments instead of relying only on event-level captions. Tested on a processed EPIC-KITCHENS subset with over 13,800 indexed frames.
`Python` `PyTorch` `FAISS` `Streamlit`

**[RoboJEC](https://github.com/sanskritijain1/RoboJEC)** — Real-time voice AI system combining speech recognition, LLM-based dialogue, and speech synthesis. Cut transcription latency from 20-30s to 2-4s by tracking down a broken component, and built a custom evaluation framework for conversation quality. Published at IEEE ICCCMLA 2025.
`Python` `faster-whisper` `spaCy`

## Elsewhere

[LinkedIn](https://linkedin.com/in/sanskriti-jain1) · sanskriti.jain0102@gmail.com
