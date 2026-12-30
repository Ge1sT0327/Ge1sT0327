# Hi, I'm Ge1sT0327 👋

Undergraduate researcher & AI engineer at the **School of Artificial Intelligence, Xidian University** (Xi'an, China).
Focused on **Vision-Language Models (LVLMs)**, **Computer Vision & Medical Imaging**, and **LLM Agent Systems**.

---

## 📄 Publication

- **Dual-Stream Feature Synergy and Prior Fusion Method for Chest X-ray Anomaly Detection**
  *ICIAAI 2026 (Singapore)* · [![DOI](https://img.shields.io/badge/DOI-10.4108%2Feai.22--5--2026.2365105-3b6fb6)](https://doi.org/10.4108/eai.22-5-2026.2365105) · [Code & Reference Implementation](https://github.com/Ge1sT0327/Dual-Stream-CXR-Anomaly-Detection)
  — Zero-shot chest X-ray anomaly detection combining ResNet50 local texture and DINOv3 anatomical-prior global context (AUC **0.8944** on Kermany CXR).

---

## 🚀 Featured Projects

### Research & Computer Vision
| Repository | Focus | Highlights |
| :--- | :--- | :--- |
| [**Dual-Stream-CXR-Anomaly-Detection**](https://github.com/Ge1sT0327/Dual-Stream-CXR-Anomaly-Detection) | Medical Imaging / Zero-Shot AD | ICIAAI 2026 reference implementation (ResNet50 + DINOv3), 71/71 offline pipeline sanity checks |
| [**DINOv3-Spatial-Injection-Hallucination-Suppression**](https://github.com/Ge1sT0327/DINOv3-Spatial-Injection-Hallucination-Suppression) | LVLM Hallucination Suppression | Frozen DINOv3 ViT-L/16 patch-token prefix (~1.58M trainable params) on Qwen2-VL-2B; cuts POPE Adversarial FPR from **96.9% → 25.4%** |
| [**VSR-Video-Super-Resolution**](https://github.com/Ge1sT0327/VSR-Video-Super-Resolution) | 4× Video Super-Resolution | PyTorch benchmark comparing BasicVSR-Light (**31.30 dB / 0.9166** on Vimeo-90K), 3D CNN, and ConvLSTM + sliding-window long-video streaming |
| [**NLP-Course-Design-Feature-Disentanglement**](https://github.com/Ge1sT0327/NLP-Course-Design-Feature-Disentanglement) | Representation Learning | β-VAE feature disentanglement on FactorMNIST with MIG, linear factor probes, latent traversal, and PCA/t-SNE visualization |

### LLM Agents & AI Engineering
| Repository | Focus | Highlights |
| :--- | :--- | :--- |
| [**helix-serve**](https://github.com/Ge1sT0327/helix-serve) | LLM Inference Systems / MLSys | Low-level disaggregated PD serving engine: real Paged & nibble-packed INT4/Hybrid KV arena (`2.46×` comp, `0.999998` cos), Numba LLVM `@njit` Flash-PagedAttention (`10.3×` speedup), joint prefix-affinity routing (`-66.1%` P99 TTFT), Roofline-adaptive speculative decoding & OpenAI SSE Visualizer |
| [**agent-runtime**](https://github.com/Ge1sT0327/agent-runtime) | Agent Infra / Durable Runtime | Zero-dep core durable execution runtime (SQLite WAL checkpoints, idempotent crash recovery, time-travel replay, HITL approval, subprocess sandbox, MCP JSON-RPC 2.0, OTLP/JSON export & FastAPI Trace Inspector) |
| [**table-understanding-agent**](https://github.com/Ge1sT0327/table-understanding-agent) | Undergraduate Thesis / LLM Agent | LLM-based table understanding agent & evaluation harness (Qwen2.5-7B + vLLM, multi-format table serialization & tool-use benchmarks) |
| [**S2S**](https://github.com/Ge1sT0327/S2S) | AI Document-to-Slides | Full-stack Django + SVG design engine turning scripts into polished slide decks with LLM layout planning and brand templates |
| [**llm-course**](https://github.com/Ge1sT0327/llm-course) | LLM App Development Curriculum | 6-module hands-on course covering Prompt Engineering, Function Calling, Advanced RAG, LangGraph Agents, LoRA SFT, and vLLM deployment |

### Systems, Edge AI & Creative Builds
| Repository | Focus | Highlights |
| :--- | :--- | :--- |
| [**ALGS-circle-prediction-project**](https://github.com/Ge1sT0327/ALGS-circle-prediction-project) | Esports ML / Vision | Multi-stage RF (81.0% 5-fold CV), LSTM/Transformer, Ring U-Net spatial heatmaps, and Gradio Web UI for Apex Legends ring pulls |
| [**AI-System-Experiments**](https://github.com/Ge1sT0327/AI-System-Experiments) | Deep Learning → Edge Deployment | 6 end-to-end labs from CIFAR-10 CNN & YOLOv5 & VGG11 channel pruning to Jetson Nano TensorRT and JetBot autonomous lane following |
| [**xidian-ai-a-test-proteus-simulation**](https://github.com/Ge1sT0327/xidian-ai-a-test-proteus-simulation) | Embedded Simulation | Proteus 8.17 + Arduino UNO + BMP180 + LCD1602 + DC motor temperature control system & Python host dashboard |
| [**changan-poetry**](https://github.com/Ge1sT0327/changan-poetry) | Creative AI Web App | Tang-Dynasty aesthetic interactive classical Chinese poetry (Shi & Ci) generator |

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-F97316?style=flat-square&logo=gradio&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA%20%2F%20TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
