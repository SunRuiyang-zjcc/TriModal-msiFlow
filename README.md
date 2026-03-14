# TriModal-msiFlow: Cross-Scale Integration of MSI, mIF, and FISH

[![Based on: msiFlow](https://img.shields.io/badge/Based%20on-msiFlow-lightgrey.svg)](https://github.com/Immunodynamics-Engel-Lab/msiflow)
[![OpenCV](https://img.shields.io/badge/opencv-%23white.svg?style=flat&logo=opencv&logoColor=white)](https://opencv.org/)

**TriModal-msiFlow** is an advanced extension of the original *msiFlow* framework (Nature Communications, 2024). It breaks the spatial resolution barrier by introducing **Fluorescence In Situ Hybridization (FISH)**, enabling the seamless cross-scale integration of the in-situ metabolome (MSI), host immune microenvironment (mIF, ~10μm), and single bacterial colonies (FISH, ~1μm).


<p align="center"><b>Figure 1: TriModal-msiFlow Concept.</b> Non-rigid co-registration of MSI, mIF, and FISH, combined with a Dual-Path Multiscale Segmentation strategy to construct a unified Spatial AnnData object.</p>

---

## 💻 System Requirements
* **Hardware:** 32GB+ RAM. A CUDA-compatible NVIDIA GPU with at least 8GB VRAM is **strictly required** for Cellpose/Deep Learning segmentation.
* **Dependencies:** `squidpy`, `opencv`, `cellpose`, `scanpy`.

## 🛠️ Installation

```bash
git clone [https://github.com/SunRuiyang-zjcc/TriModal-msiFlow.git](https://github.com/SunRuiyang-zjcc/TriModal-msiFlow.git)
cd TriModal-msiFlow
conda env create -f environment.yml
conda activate trimodal_msiflow_env
