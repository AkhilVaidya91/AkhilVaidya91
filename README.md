<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=180&section=header&text=Akhil%20Vaidya&fontSize=48&fontColor=ffffff&fontAlignY=35&desc=AI%20%2F%20ML%20Engineer%20%7C%20MS%20Computer%20Science%20%40%20NC%20State&descSize=16&descAlignY=57" width="100%" alt="Akhil Vaidya - AI/ML Engineer, MS Computer Science at NC State" />

[![Portfolio](https://img.shields.io/badge/Portfolio-111827?style=for-the-badge&logo=githubpages&logoColor=white)](https://akhilvaidya91.github.io/Portfolio/)
[![Resume](https://img.shields.io/badge/Resume-B91C1C?style=for-the-badge&logo=readthedocs&logoColor=white)](https://akhilvaidya91.github.io/Portfolio/resume/AKHIL_VAIDYA_RESUME.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/akhil-vaidya-90487a257/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:avaidya3@ncsu.edu)

**Open to Summer 2027 internships in ML, AI and Software Engineering**

</div>

---

## About

I build LLM systems: inference servers, constrained decoders, retrieval pipelines and agent workflows.

- **Studying:** MS in Computer Science, NC State University (2026 - 2028)
- **Working on:** multi-GPU LLM serving with vLLM and Ray at NC State
- **Published in:** Elsevier *Knowledge-Based Systems*, IEEE and Springer (accepted)

<div align="center">

| 260 ms | 2.1x | 96.5% | 98.75% |
|:---:|:---:|:---:|:---:|
| p95 TTFT serving 300+ users | lower latency in structured decoding | F1 on thematic classification | Top-1 vehicle re-identification |

</div>

---

## Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### [SchemaForge](https://github.com/AkhilVaidya91/schemaforge)
**Structured-output LLM inference engine**

- Custom generation loop with DeltaNet / attention cache management
- JSON Schema constrained decoder over a 248k-token vocabulary
- Schema compliance **62.5% to 100%** on JSONSchemaBench
- **1.21x** Hugging Face throughput (fp32), **2.1x** lower latency

`PyTorch` `Hugging Face` `FastAPI`

</td>
<td width="50%" valign="top">

### [MedRAG](https://github.com/AkhilVaidya91/MedRAG)
**Multimodal RAG for radiology report QA** | [Live demo](https://akhilvaidya91.github.io/MedRAG/)

- Retrieval over **30,000+** MIMIC-CXR samples using MedSigLIP-448
- MedGemma 1.5 4B on vLLM (A100), Gemma 4 on AWS Bedrock
- Docker, CI/CD, Prometheus and Grafana monitoring

`FastAPI` `pgvector` `vLLM` `AWS Bedrock`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [QualiVec](https://github.com/AkhilVaidya91/QualiVec)
**Open-source qualitative content analysis** | [Paper](https://doi.org/10.1016/j.knosys.2025.114926)

- FAISS-based RAG framework that labels documents by theme
- **96.5% F1** against human-coded benchmarks, Cohen's kappa **0.84**
- Cut manual review time by **20x+**

`Transformers` `FAISS` `Python`

</td>
<td width="50%" valign="top">

### [ForestAudio](https://github.com/AkhilVaidya91/ForestAudio)
**Edge-cloud detection of illegal logging**

- Raspberry Pi nodes with MEMS microphones
- **86%** edge accuracy at under **20 ms** latency
- LightGBM on device, transformer re-check in the cloud

`LightGBM` `MLflow` `DVC` `Optuna`

</td>
</tr>
</table>

<details>
<summary><b>More projects</b></summary>
<br>

| Project | Stack | Summary |
|---|---|---|
| [Sparsity in Vision Transformers](https://github.com/AkhilVaidya91/Sparsity-in-ViT) | PyTorch, TensorRT | Structured pruning of a traffic sign ViT on an NVIDIA T4 |
| [ViT from Scratch](https://github.com/AkhilVaidya91/ViT-From-Scratch) | PyTorch, OpenCV, Gradio | 17.8M parameter ViT, 96.58% test accuracy on GTSRB |
| Traffic Sign Recognition | YOLOv8, VGG16, Random Forest | 99.34% mAP50 two-stage hybrid model |
| Functional Map Generator | TensorFlow Hub, scikit-learn | Semi-supervised urban zone classification |
| Fashion Recommender | TensorFlow, NLTK, Streamlit | Outfit generation with image embeddings and Gemini |
| Seller Rating and Forecasting | Flask, Statsmodels | R2 > 0.97 rating prediction, ARIMA forecasts with < 5% error |
| Plant Disease Classifier | TensorFlow | CBAM attention raised VGG16 accuracy from 95% to 99% |

</details>

---

## Experience

**AI Intern** - NC State Libraries, Esports Lab `Oct 2026 - Present`
- Deployed Gemma 4 12B QAT on single and multi-GPU clusters for 300+ active users
- Built multi-GPU inference with vLLM, Ray and pipeline parallelism, reaching 260 ms p95 TTFT

**Software Developer, Agentic Analytics** - S. P. Jain Institute of Management and Research `Oct 2024 - Jun 2026`
- Built LangGraph + Apify MCP pipelines covering 500+ organizations and 1,250+ documents
- Developed QualiVec and validated it on 100+ corporate annual reports

**Student Researcher, Computer Vision** - IIT Patna `Jan 2025 - Jun 2025`
- Swin Transformer Siamese network for vehicle re-identification, 10.6% above CNN baselines
- Added YOLOv12 detection (mAP@50 = 0.851) and benchmarked 8 architectures

**Software Developer Intern** - Six Ladders `Jun 2024 - Aug 2024`
- FastAPI service for handwritten exam segmentation (86% question-grouping accuracy)
- Multi-agent Llama 3.1 70B workflow for personalized learning roadmaps

---

## Publications

| Paper | Venue | Link |
|---|---|---|
| Decision Support Content Analysis (QualiVec) | *Knowledge-Based Systems*, Elsevier, 2025 | [DOI](https://doi.org/10.1016/j.knosys.2025.114926) |
| Automated Urban Zone Classification | IEEE ICERECT 2025 | [DOI](https://doi.org/10.1109/ICERECT65215.2025.11379759) |
| Traffic Sign Recognition System | IEEE SSITCON 2024 | [DOI](https://doi.org/10.1109/SSITCON62437.2024.10795884) |
| Vehicle Fingerprinting via Swin Transformer | Springer TIPCE 2025 | Accepted |

---

## Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=py,cpp,js,pytorch,tensorflow,sklearn,fastapi,react,nodejs,docker,kubernetes,aws,azure,postgres,mysql,mongodb,githubactions,git,prometheus,grafana&perline=10" alt="Tech stack icons" />

</div>

| Area | Tools |
|---|---|
| **LLMs and Agents** | vLLM, Ray, LangGraph, LangChain, MCP, RAG, Transformers |
| **ML and Optimization** | PyTorch, ONNX, TensorFlow, scikit-learn, MLflow, pruning, quantization |
| **Data** | SQL, MongoDB, PySpark, pgvector, FAISS |
| **Cloud and Ops** | AWS (Bedrock, SageMaker), Azure, Docker, Kubernetes, CI/CD |
| **Monitoring and BI** | Prometheus, Grafana, Power BI, Tableau |

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=100&section=footer" width="100%" alt="" />

</div>
