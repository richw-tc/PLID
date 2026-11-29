<p align="center">
  <img src="assets/PLID.svg" alt="PLID" width="900" />
</p>

<h2 align="center" style="text-align: center;">Pixel–Latent Integration for High-Fidelity Image Motion Deblurring<br>with One-Step Diffusion</h2>

<p align="center">
  <a href="https://richw-tc.github.io/">Tianchen Wang</a><sup>1</sup> &nbsp;·&nbsp; <a href="https://xyliu339.github.io/">Xiaoyang Liu</a><sup>1</sup> &nbsp;·&nbsp; <a href="https://zheng-chen.cn/">Zheng Chen</a><sup>1</sup> &nbsp;·&nbsp; <a href="https://github.com/faithxuz">Zihang Xu</a><sup>1</sup> &nbsp;·&nbsp; Yuqian Zhang<sup>2</sup><br>
  Yang Lu<sup>2</sup> &nbsp;·&nbsp; Chaoyu Feng<sup>3</sup> &nbsp;·&nbsp; Dongqing Zou<sup>2</sup> &nbsp;·&nbsp; <a href="http://yulunzhang.com/">Yulun Zhang</a><sup>1</sup>
</p>

<p align="center">
  <sup>1</sup> Shanghai Jiao Tong University &nbsp;&nbsp; <sup>2</sup> Xiaomi Corporation<br>
  <sup>3</sup> Dalian University of Technology
</p>

<p align="center">
  <a href="https://hits.dwyl.com/richw-tc/PLID"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fhits.dwyl.com%2Frichw-tc%2FPLID.json&amp;label=Visitors&amp;color=84cc16&amp;style=flat" alt="Visitors" height="24" /></a>
  &nbsp;<a href="https://github.com/richw-tc/PLID/releases"><img src="https://img.shields.io/badge/Downloads-Coming%20soon-14532d?style=flat" alt="Downloads — Coming soon" height="24" /></a>
  &nbsp;<a href="https://github.com/richw-tc/PLID/stargazers"><img src="https://img.shields.io/github/stars/richw-tc/PLID" alt="GitHub Stars" height="24" /></a>
</p>

<p align="center">
  &nbsp;<a href="https://github.com/richw-tc/PLID"><img src="https://img.shields.io/badge/Code-Coming%20soon-181717?logo=github&amp;logoColor=white" alt="Code — Coming soon" height="24" /></a>
  &nbsp;<a title="Paper — Coming soon"><img src="https://img.shields.io/badge/Paper-PDF-7c3aed" alt="Paper PDF" height="24" /></a>
  &nbsp;<a title="Supplement — Coming soon"><img src="https://img.shields.io/badge/Supplement-PDF-0ea5e9" alt="Supplementary material PDF" height="24" /></a>
</p>


## 🔥🔥🔥 News
- 🎉 **2026-11-30:** This repository is created.


---
> **Abstract:** Large-scale pretrained generative models offer rich image priors for motion deblurring, yet faithfully reconstructing the underlying sharp image remains challenging. Coarse semantic conditioning can leave local structures under-constrained, while latent compression can weaken the spatial information required for accurate pixel reconstruction. We propose PLID, a one-step deblurring framework that combines structurally guided latent restoration with pixel-level residual refinement. Built upon a pretrained multimodal diffusion transformer, PLID introduces DINO-based Structural Guidance (DSG), which predicts sharp-image DINO features from blurry observations to provide target-aligned semantic and structural guidance for latent restoration. Conditioned on the restored latent, our Latent-Conditioned Patch-to-Pixel Refinement (LPPR) module takes the original blurry image as input and predicts an RGB residual to refine the decoded reconstruction. Its patch-to-pixel refinement combines regional blur context with spatially aligned pixel-wise corrections, enabling efficient fine-detail recovery at the original image resolution. Experiments show that PLID outperforms all evaluated pretrained diffusion baselines on full-reference metrics, while matching or surpassing other state-of-the-art restoration methods in perceptual quality and maintaining low inference latency.

<p align="center">
  <a href="assets/figs/arXiv-fig1.png"><img src="assets/figs/arXiv-fig1.png" alt="Visual comparison of motion deblurring results" width="46%" /></a>
  &nbsp;
  <a href="assets/figs/arXiv-realblurj_bubble.png"><img src="assets/figs/arXiv-realblurj_bubble.png" alt="RealBlur-J bubble chart comparing PSNR, LPIPS, and inference time" width="50%" /></a>
</p>

---

## 💡 Methodology
PLID is a one-step deblurring framework built on a pretrained multimodal diffusion transformer. It employs **DINO-based Structural Guidance (DSG)** to provide structural and semantic priors for latent restoration. Building on the restored latent, **Latent-Conditioned Patch-to-Pixel Refinement (LPPR)** predicts a pixel-level RGB residual for fine-detail recovery.

<p align="center">
  <a href="assets/figs/architecture.png"><img src="assets/figs/architecture.png" alt="Overview of the PLID architecture, including DINO-based Structural Guidance and Latent-Conditioned Patch-to-Pixel Refinement" width="100%" /></a>
</p>

## 📊 Results

<details open>
<summary><b>Quantitative comparisons</b></summary>

<p align="center">
  <a href="assets/figs/quantitative_comparisons.png"><img src="assets/figs/quantitative_comparisons.png" alt="Quantitative comparisons of PLID and baseline methods on GoPro, RealBlur-J, ReLoBlur, and RSBlur" width="100%" /></a>
</p>

</details>

<details open>
<summary><b>Visual comparisons</b> on RSBlur, ReLoBlur, and RealBlur-J. For more visualizations, please refer to the supplementary material.</summary>

<p align="center">
  <a href="assets/figs/arXiv-fig5.png"><img src="assets/figs/arXiv-fig5.png" alt="Qualitative comparison of PLID and baseline motion deblurring methods" width="100%" /></a>
</p>

</details>

## 📎 Citation



## 🔗 Contents

- [ ] Datasets
- [ ] Models
- [ ] Training
- [ ] Testing
- [ ] Citation
