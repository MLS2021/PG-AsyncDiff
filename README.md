# PG-AsyncDiff

**PG-AsyncDiff: Physics-guided asynchronous SAR diffusion for long-gap optical time-series reconstruction across heterogeneous surface dynamics**

Zheng Luo<sup>1</sup>, Zhenfeng Shao<sup>1,\*</sup>, Hong Shu<sup>1,\*</sup>, Zhizheng Zhang<sup>1</sup>, Bo Liu<sup>1</sup>, Bingwei Hui<sup>2</sup>, Yi Bao<sup>3,1</sup>

<sup>1</sup> State Key Laboratory of Information Engineering in Surveying, Mapping and Remote Sensing, Wuhan University, Wuhan 430079, China  
<sup>2</sup> Key Laboratory of Automatic Target Recognition, School of Electronic Science, National University of Defense Technology, 410073, China  
<sup>3</sup> Institute of Space Earth Science, Nanjing University, Suzhou, China  
<sup>\*</sup> Corresponding authors

---

## Overview

**PG-AsyncDiff** is a physics-guided asynchronous SAR–optical residual diffusion framework for reconstructing long-gap (30-day to 60-day+) Sentinel-2 optical satellite image time series (SITS) across heterogeneous land-surface dynamics (cropland, wetland, urban, and mountainous forest).

Key components:
- **Optical-Anchored Full-Sequence Residual Diffusion**: Anchors a full-sequence residual diffusion backbone on real-date optical linear interpolation to preserve annual phenological context and radiometric boundary calibration.
- **Continuous-Time Directed Asynchronous SAR Conditioning**: Encodes irregular Sentinel-1 VV/VH observations directly along their true temporal offsets relative to each optical query date, removing the need for synchronous SAR–optical pairing.
- **Global–Local SAR Residual Gating & Multi-Scale Refinement**: Modulates intra-gap reflectance updates according to observed annual and local backscatter activity.
- **Post-RMS Stability-Guided Sampling (GG-PGS)**: A training-free, step-adaptive physics-guided DDIM sampling rule that suppresses stochastic generative drift over quasi-static urban and mountainous terrain while preserving dynamic cropland NDVI and wetland NDWI transitions.

---

## Release Status

This repository serves as the official code and benchmark release hub for PG-AsyncDiff. The manuscript is currently under review.

Upon publication, we will release:
- [ ] Training and 10-step DDIM / GG-PGS inference code (`PG-AsyncDiff`)
- [ ] Pretrained model checkpoints for **MultiScene-Async-SITS-v1** and **SODAS**
- [ ] Spatial split definitions, evaluation manifests, and Google Earth Engine (GEE) data preparation scripts for **MultiScene-Async-SITS-v1**
- [ ] Evaluation scripts for 30-day/60-day continuous gaps, boundary-degradation protocols, and downstream NDVI/NDWI analyses

---

## Data Availability

- **Sentinel-2 L2A** and **Sentinel-1 GRD** imagery used to construct *MultiScene-Async-SITS-v1* are publicly accessible via Google Earth Engine and the Copernicus Data Space Ecosystem.
- The public **SODAS** benchmark is available from its original release.

---

## Citation

If you find this work useful for your research, please consider citing our paper (BibTeX will be updated upon publication):

```bibtex
@article{Luo_PGAsyncDiff,
  title   = {{PG-AsyncDiff}: Physics-guided asynchronous {SAR} diffusion for long-gap optical time-series reconstruction across heterogeneous surface dynamics},
  author  = {Luo, Zheng and Shao, Zhenfeng and Shu, Hong and Zhang, Zhizheng and Liu, Bo and Hui, Bingwei and Bao, Yi},
  journal = {Remote Sensing of Environment (Under Review)},
  year    = {2026}
}
```
