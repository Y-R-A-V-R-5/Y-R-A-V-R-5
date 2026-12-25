<div align="center">

# Adithya Vardhan Reddy

**Applied ML Engineer · Computer Vision · Multimodal Systems · ML Reliability**

[![GitHub](https://img.shields.io/badge/GitHub-Y--R--A--V--R--5-181717?style=for-the-badge&logo=github)](https://github.com/Y-R-A-V-R-5)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/yravr/)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail)](mailto:adithyavardhanreddy2003@gmail.com)

</div>

I build and study machine learning systems where **accuracy, latency, memory, stability, and deployment constraints matter together**.

My work spans production-oriented computer vision, multimodal intelligence, multi-object tracking, speech emotion recognition, agricultural diagnostics, and controlled architecture research. I focus on controlled experiments, measurable trade-offs, and reproducible systems rather than benchmark-only outcomes.

---

## Engineering Focus

```text
Applied ML Systems
├── Computer Vision
│   ├── Object detection
│   ├── Multi-object tracking
│   ├── PPE and aerial analytics
│   └── Footfall and crowd analytics
├── Multimodal ML
│   ├── Vision-language models
│   ├── Retrieval and clustering
│   └── Explainable crop diagnostics
├── ML Reliability
│   ├── Noise and drift sensitivity
│   ├── Resolution and scaling behavior
│   ├── Capacity and representation fragility
│   └── Stability across seeds and splits
└── Production Engineering
    ├── Reproducible configuration
    ├── Model release and hash verification
    ├── FastAPI and interactive dashboards
    ├── GPU/CPU profiling
    └── ONNX and OpenVINO deployment
```

---

## Selected Work

### Production AI Systems

| Project | Engineering value |
|---|---|
| [VisualOps](https://github.com/Y-R-A-V-R-5/VisualOps) | Production-oriented construction PPE detection with resumable YOLO experiments, Optuna tuning, held-out evaluation, release gating, hash verification, SQLite history, FastAPI, and model dashboards. Current release: YOLO26s, 9.47M parameters, test mAP50-95 `0.6086`. |
| [AerialVision](https://github.com/Y-R-A-V-R-5/AerialVision) | End-to-end aerial detection and MOT pipeline for VisDrone-MOT with YOLO, ByteTrack, BoT-SORT, detection/tracking evaluation, compression, and video/frame inference. |
| [vision-footfall-tracker](https://github.com/Y-R-A-V-R-5/vision-footfall-tracker) | Real-time head detection and entry/exit analytics for CCTV and overhead scenes, with ROI logic, tracker comparison, Streamlit dashboards, and exportable reports. |
| [VoxEmo](https://github.com/Y-R-A-V-R-5/VoxEmo) | Controlled speech emotion recognition study across CREMA-D, RAVDESS, SAVEE, and TESS with speaker-independent splits, feature ablations, recurrent architectures, and deployment tooling. |

### Multimodal and Explainable ML

| Project | Engineering value |
|---|---|
| [AgriXAI](https://github.com/Y-R-A-V-R-5/AgriXAI) | CLIP and LoRA-based crop disease framework with low-VRAM optimization and Grad-CAM, SHAP, and LIME explanations. Reported LoRA results improve accuracy from `64.2%` to `92.8%` and F1 from `0.61` to `0.91` on its benchmark setup. |

### Architecture and Efficiency Research

| Project | Research value |
|---|---|
| [resomap](https://github.com/Y-R-A-V-R-5/resomap) | Resolution sensitivity and cost study across architectures, linking accuracy, memory, latency, and input resolution to identify practical deployment sweet spots. |
| [DownScaleXR](https://github.com/Y-R-A-V-R-5/DownScaleXR) | Isolated study of pooling and strided-convolution downsampling under CPU constraints and noisy chest X-ray supervision. |
| [layerscale](https://github.com/Y-R-A-V-R-5/layerscale) | Controlled YOLOv8 width-versus-depth scaling study measuring accuracy, speed, model size, and training cost. One depth variant reported about `+50%` faster inference and `-43%` model size in the repository analysis. |
| [hybrids](https://github.com/Y-R-A-V-R-5/hybrids) | YOLO structural experiments exploring C3K2, CIB, and SCDown compatibility, topology propagation, and CPU-versus-small-object trade-offs. |
| [FragileML](https://github.com/Y-R-A-V-R-5/FragileML) | Multi-axis reliability study across capacity, label/feature fidelity, stability, representation, and temporal drift. |

### Tracking Research

| Project | Research value |
|---|---|
| [VisionTracker](https://github.com/Y-R-A-V-R-5/VisionTracker) | Annotation-free benchmarking of SORT, DeepSORT, and OCSORT with track lifetime, ID switches, bounding-box volatility, trajectory plots, and tracked videos. |

---

## Technical Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**ML and Computer Vision**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Ultralytics](https://img.shields.io/badge/Ultralytics-111827?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

**Systems and Serving**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![Optuna](https://img.shields.io/badge/Optuna-4A90E2?style=flat-square)

**Experiment and Deployment Formats**

- ONNX, ONNX Runtime, and OpenVINO
- Mixed precision and GPU memory profiling
- CUDA and CPU inference
- MLflow and DagsHub experiment tracking
- Jupyter, YAML-driven configurations, and repeatable CLIs
- SHAP, LIME, Grad-CAM, UMAP, FAISS, and CLIP

---

## How I Approach ML

- Start from the deployment constraint, not only the benchmark objective.
- Separate model-selection data from final test evidence.
- Treat train, validation, and test behavior as distinct engineering signals.
- Quantify latency, memory, model size, stability, and accuracy together.
- Use isolated ablations to identify the cause of performance changes.
- Prefer reproducible stage-based pipelines over opaque notebook-only workflows.
- Verify serving artifacts and release contracts before deployment.
- Surface uncertainty, hardware-specific results, and known limitations explicitly.

---

## Current Interests

- Efficient vision architectures for constrained GPU and CPU environments
- Reliable tracking under occlusion and distribution shift
- Multimodal retrieval and agricultural AI
- Model sensitivity to resolution, noise, fidelity, and temporal drift
- Architecture-level contributions that preserve small-object information
- Practical model release, observability, and deployment governance

---

## GitHub Activity

<div align="center">

[![GitHub Stats](https://github-readme-stats.vercel.app/api?username=Y-R-A-V-R-5&show_icons=true&hide_border=true&theme=transparent)](https://github.com/Y-R-A-V-R-5)
[![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Y-R-A-V-R-5&layout=compact&hide_border=true&theme=transparent)](https://github.com/Y-R-A-V-R-5)

</div>

---

<div align="center">

**Building ML systems that are measurable, reproducible, and useful beyond the leaderboard.**

</div>
